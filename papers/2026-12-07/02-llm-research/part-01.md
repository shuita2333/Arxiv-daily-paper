# 🧠 大模型相关研究 | 2026年12月07日

> 本类共 **274** 篇论文：已确认 **254** 篇，待复核 **20** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**1-50**（第 1/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：**1-50** | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-274](./part-06.md)

---

### 1. [Lead into Gold: The Surprising Effect of Symbolically Generated Deduction Data on LLMs](https://arxiv.org/abs/2612.04365)

**<font color=#1a73e8>作者：</font>** Filipe Laitenberger, Dawid Jan Kopiczko, Patrick Haller 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Synthetic data now supplies much of the instruction tuning of language models, and it is usually written by another language model with the goal of sounding as natural as possible. We ask whether data at the opposite extreme also helps, a corpus of multi-hop deduction problems and their solutions that a short program generates with no model in the loop. The documents are correct by construction, but they carry no world knowledge and they name their constants abstractly. We replace a small fraction of a standard instruction-tuning mixture with such documents while holding the number of training examples fixed. On Qwen2.5-7B, replacing 5 to 10 percent of the mixture raises accuracy by 14 points on ProofWriter, 6 points on FOLIO, 7 points on the multi-step subtasks of BIG-Bench Hard and up to 7 points on the quantitative items of GPQA-Diamond, and it leaves general benchmarks unchanged. These benchmarks cover formal logic, language inference, word problems and the sciences, so the gain is not confined to the domain of the added documents. The gain on ProofWriter holds on models of 3 families and from 3B to 32B parameters. As little as 1 percent of the mixture teaches the model to write long derivations that a symbolic checker accepts, an ability that no baseline model in our study has. Two mechanisms account for the gains. The model learns to carry an intermediate conclusion forward through a chain of steps instead of restarting from the premises, and it stops preferring one answer label over the others, a bias we trace to the instruction corpus itself. Data of this kind costs almost nothing to produce and needs no teacher model, so it is available to anyone who trains for multi-step reasoning.

---


### 2. [MORS: Metric-ORthogonal Sparse Factorization for Loss-Aware LLM Compression](https://arxiv.org/abs/2612.04379)

**<font color=#1a73e8>作者：</font>** Denis Makhov, Magauiya Zhussip, Stamatis Lefkimmiatis  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Sparse dictionary learning has shown advantages over SVD-based compression by providing a more flexible weight representation, yet loss-aware formulations have remained largely confined to low-rank methods. We introduce $\mathbf{MORS}$, a loss-aware sparse dictionary learning framework that incorporates second-order information from a Kronecker-factored empirical Fisher approximation into both the factorization objective and compression allocation. MORS optimizes the factorization directly in the original weight domain while constraining the dictionary to be orthogonal under the activation-side curvature metric. The general formulation supports full output-side curvature, while a diagonal surrogate decouples sparse support selection and admits efficient closed-form updates. Across diverse model families and compression ratios, MORS consistently outperforms strong SVD-based baselines, establishing loss-aware sparse dictionary compression as a competitive alternative to low-rank factorization.

---


### 3. [Harness or Fine-Tuning? Execution-Verified Agents for Qiskit-to-CUDA-Q Porting](https://arxiv.org/abs/2612.04403)

**<font color=#1a73e8>作者：</font>** Ana Paula Appel  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> A previous study found that fine-tuning a small open model for Qiskit-to-CUDA-Q translation ties a 4-shot prompt and that no model translated any of 27 real QED-C kernels. We ask whether an agent harness -- a loop in which the model runs code and checks its result -- is an alternative to fine-tuning, which parts matter, what each option costs, and when to use both. With the same execution-based verifier (correct only if the kernel matches the Qiskit reference state), a 3B-active mixture-of-experts model (Nemotron Cascade 2 30B-A3B) reaches 97% [89-99] on 60 tasks and 93.8% on all 640 with the full harness, against 0% in a single attempt. API knowledge and verification in the loop are what matter; a weak run-only verifier keeps most of the gain. Models without tool-use post-training do not gain from the loop (dense 4B/7B; Llama 4 Scout, 17B active). A fine-tuned 7B code model matches the harness on the sample at a fifth of the compute, but drops on unseen style (80% vs. 90.5%) and real QED-C kernels (where the harness reaches 63-100%). A verifier-gated cascade -- fine-tuned 7B first, harness only on rejection -- reaches 98.9% on all 640 tasks, 5 points above either system alone, at a third of the harness compute. Translating every prompt from Portuguese to English changed no result significantly on 60 tasks. The choice depends on whether the base model can use the loop and on how far inputs drift from training.

---


### 4. [Objev: A Unified Object-Centric Decision Model](https://arxiv.org/abs/2612.04416)

**<font color=#1a73e8>作者：</font>** Kaining Ying, Henghui Ding  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We study whether a single candidate-selection model can make object-level decisions across image referring, reasoning segmentation, video track selection, and object association. We present Objev, which takes an image or video, a question, and candidate masks, boxes, or tracks from an external generator, and outputs a probability for every candidate in one forward pass to select one, several, or no instances. Each candidate enters a vision-language model as a hybrid instance, a token pooled from the model's own visual features followed by its box as text, and a Yes/No readout scores all candidates without generating an answer. One checkpoint per scale (0.8B, 4B, and 9B) is trained on all tasks. We also introduce Objev-Bench, groups of related image and video questions whose answers must stay fixed when options are reordered or added, and must change when the question, the referenced instance, or the target changes. Objev-4B achieves 64.6% exact-set accuracy on Objev-Bench test, against at most 18.2% for released decision models, and 77.8 gIoU on gRefCOCO val versus 68.9 for RAS-13B using the same candidates. Because a RAS-style selector trained with the same backbone and data matches Objev-4B there, this lead stems mostly from backbone and data. Under the same training recipe, hybrid instances outperform text boxes and object tokens by 3.0 and 1.8 points on Objev-Bench test, while generating the answer is more accurate but slower. Accuracy is bounded by candidate recall and by the question types seen in training.

---


### 5. [SKILLTIDE: Managing the Tencent Machine Learning Platform Agent with Evolving Skills](https://arxiv.org/abs/2612.04441)

**<font color=#1a73e8>作者：</font>** Xiaokai Zhou, Qihang He, Keyao Ding 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> At Tencent, a large language model (LLM) agent automates training, evaluation, and deployment workflows on an enterprise machine learning (ML) platform. Its skills encode reusable task procedures, which must continually adapt to evolving tools, resources, and user requirements in production. Existing skill optimization methods assume clean task cases, directly actionable feedback, and a fixed evaluation set, none of which production provides. In this paper, we present SkillTide, which manages this platform agent by evolving its skills from production feedback. To address fragmented and unlabeled feedback, we use evidence-based case construction, which recovers task boundaries from multi-turn sessions and judges task completion from the execution records that confirm the requested outcome. To address unscoped skill edits, we use governed skill evolution, which standardizes skill structure, attributes each discrepancy to its cause, and applies localized corrections to skill specifications and code. To address evaluation sets that decay and cannot be replayed, we use continual evaluation, which replays read-only tasks against refreshed resources, simulates state-changing tasks from execution history, and checks regressions against historical behavior. Post-release executions then supply cases for the next round, forming a data flywheel. In a six-month deployment serving 1,277 monthly active users across 30 teams, tasks with skill-related deficiencies fall from 15.29% to 3.05% over the latest three months. Over the same period, the share of tasks handled without any deficiency rises from 68.75% to 89.19% within six weeks and stays above 87%. In a one-week comparison involving ten engineers, SkillTide reduces mean repair effort by 89.8%, with production-confirmed repair rates above 97%.

---


### 6. [Data Diversity Matters: How Varied Data Mixtures Lead to Robust Pretrained Language Models for Luxembourgish](https://arxiv.org/abs/2612.04461)

**<font color=#1a73e8>作者：</font>** Anne-Marie Lutgen, Felicia Körner, Alistair Plum 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> In Natural Language Processing, linguistic variation is frequently treated as noise to be normalised rather than an inherent characteristic of language. This risks collapsing diversity rather than representing it. To instead intentionally include variation in model pretraining, we explore standard-variety alignment within a single language. Using Luxembourgish as a case study, we examine data including the orthographic standard and the non-standard variety. We pretrain encoder models varying in size and data mixture, and compare tokenisers trained on different mixtures. We analyse word-level alignment in the embedding space and evaluate models on different downstream tasks (standard and non-standard). Our main contribution is the first fine-grained analysis of several pretraining data strategies for Luxembourgish encoders with different amounts of variation. We find that diversity through training on non-parallel data leads to a more aligned embedding space, and that training the tokeniser on data with more variation leads to improved robustness and performance. Finally, we present LUNI, a new Luxembourgish encoder that is more robust to occurring variation than existing Luxembourgish encoders.

---


### 7. [LOCAL: Local-Curvature Advantage Logit Regression for Scalable Policy Optimization](https://arxiv.org/abs/2612.04462)

**<font color=#1a73e8>作者：</font>** Yingxiao Huo, Yihe Zhou, Adrian Mircea Nenu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Policy optimization should account for how parameter updates change the policy distribution rather than their magnitude in parameter space. Natural policy gradient (NPG) and policy mirror descent (PMD) achieve this through parameter-space and state-wise curvature, respectively, and yield the same Boltzmann policy update for tabular softmax policies. This update determines the target logits only up to a state-dependent offset (SDO), since adding a common constant to all logits leaves the policy unchanged. While therefore negligible in the tabular setting, we show that the SDO becomes consequential under function approximation: fixing it during target fitting alters the curvature beyond the local Fisher geometry. We introduce LOCAL (Local-Curvature Advantage Logit Regression), which analytically profiles out the SDO and regresses only the policy-relevant relative logit changes. We show that the resulting objective preserves the local Fisher curvature in logit space and that its local linearization recovers NPG. We further derive a first-order implementation and a Top-$K$ approximation that makes the method practical for very large action spaces. LOCAL outperforms strong baselines on Atari and Procgen and performs comparably to PPO and GRPO in LLM post-training with RLHF and RLVR, showing that properly handling this seemingly redundant degree of freedom is important for policy learning with function approximation.

---


### 8. [ORGWorld: Benchmarking AI Agents as Collaborative Coworkers in Realistic Company Environments](https://arxiv.org/abs/2612.04464)

**<font color=#1a73e8>作者：</font>** Yingpeng Ma, Yifei Leng, Yixin Huang 等 14 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Can an agent carry out a full day of organizational work correctly without supervision? Such work requires an agent to infer obligations, reprioritize ongoing work as conditions change, and coordinate with colleagues under time constraints. Existing agent benchmarks provide limited evidence of whether agents can reliably fulfill organizational responsibilities under these combined demands. We introduce ORGWorld, a benchmark of 56 simulated company environments, each a full nine-hour workday built around nine business systems, a company handbook, and 15 simulated colleagues. Each workday combines routine operational responsibilities with a cross-department project whose subtasks only colleagues can complete, requiring agents to carry company procedures through dependent steps and maintain progress across responsibilities as new events arrive. We combine expert review and solvability checks with programmatic verification of business outcomes, prohibited actions, and temporal constraints. A workday is solved only when all required responsibilities are completed and no prohibited action occurs. Across 18 frontier models, Claude Fable 5.2 solves 69.6% of workdays and Gemini 4 Carbon solves 55.4%, while 13 models remain below 20%. These results reveal a substantial gap between current frontier agents and the reliability required to carry out organizational work autonomously.

---


### 9. [WikiVideoQA: Linking Videos to Encyclopedic Knowledge](https://arxiv.org/abs/2612.04507)

**<font color=#1a73e8>作者：</font>** Marco Morini, Tobia Poppi, Sara Sarto 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Many questions about real-world videos cannot be answered from their visual content alone, as they require identifying the specific entity on screen and recalling long-tail knowledge that video language models often lack. For images, this problem is typically addressed by retrieving external documents, assuming that the entity is clearly visible in a single, curated image. In videos, however, the same entity may appear only briefly, under occlusion, or across shifting viewpoints, making the localization of visual evidence about the entity an integral part of the problem. To foster research in this direction, we introduce WikiVideoQA, the first large-scale dataset for knowledge-based video question answering paired with controlled Wikipedia corpora. It contains 108.5k question--answer pairs over 15.5k video--entity pairs, filtered by a human-aligned multimodal judge and grounded in reference Wikipedia pages and supporting passages, together with two nested knowledge bases of 200k and 2M pages. Benchmarking several video language models, we show that retrieval is a more effective lever than scale, and that it enables a 9B model to surpass open models up to 40$\times$ larger. Still, current retrievers leave a large margin with respect to an oracle provided with the reference page, and their effectiveness on visually dynamic videos strongly depends on the selected input frames.

---


### 10. [When Text Lies, Patches Don't: Jacobian Lenses for Object Hallucination Detection in Multimodal LLMs](https://arxiv.org/abs/2612.04517)

**<font color=#1a73e8>作者：</font>** Davide Bucciarelli, Chongzhe Zhang, Driton Salihu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> While Multimodal Large Language Models (MLLMs) exhibit remarkable capabilities, they remain prone to hallucinating nonexistent objects when describing visual scenes. A natural approach to detect such hallucinations is to inspect intermediate hidden states via representation lenses to verify whether a generated object is genuinely supported by visual evidence. However, existing approaches fail when applied to visual tokens, which are typically masked from the language-modeling loss during training and follow a distribution misaligned with that of textual tokens. In this work, we decode intermediate visual representations by introducing a closed-form Jacobian lens that maps visual tokens to the vocabulary space by computing the sensitivity of supervised textual outputs with respect to intermediate visual states. Across semantic segmentation evaluations, our lens decodes object content with substantially higher accuracy than existing representation lenses throughout the network. We then show that multi-layer visual evidence extracted via our lens, paired with a text-side decoding state, provides strong complementary signals for object hallucination detection. Combining both sources with a lightweight linear classifier, our detector, JAMES (JAcobian MEntion Scorer), achieves state-of-the-art performance on COCO (up to 95.6 AUROC) and generalizes zero-shot to Objects365 and Pascal VOC, outperforming 14 recent competitors across six different MLLM backbones.

---


### 11. [Compiling Deterministic and Continuous Programs into Pretrained Transformer Weights](https://arxiv.org/abs/2612.04520)

**<font color=#1a73e8>作者：</font>** Mark Marosi  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Sparse Mixture-of-Experts (MoE) language models leave hundreds of routed experts inactive on calibration prose, creating dormant parameter banks inside pretrained weights. Here we introduce Dominant-Beacon Orthogonal Preemption, a closed-form, zero-gradient compilation method that embeds stateful deterministic and continuous programs exclusively inside calibration-cold experts while keeping every tensor shape, the parameter count, every attention layer, every shared expert, and both vocabulary matrices bit-identical. Triggered by an orthogonal router beacon, these cold-expert circuits execute multi-tenant arithmetic, continuous quantum simulation, in-weight backpropagation, cellular automata, three-dimensional ray casting, and a stateful three-map game engine across distinct MoE architectures. Across three representative compiled builds screened on five capability benchmarks and held-out web text , observed capability changes are small and every paired confidence interval spans zero---in sharp contrast to our dense-host construction, where subspace eviction degrades reasoning accuracy---while cold-expert circuits retain accuracy through moderate benign fine-tuning before decaying over longer horizons due to coupled cold-expert and attention drift. Crucially, calibration-coldness itself is a trivial signature: blindly pruning the least-routed experts removes cold-expert payloads with no detector, and layer-normalized spectral forensics separate tested cold-expert camouflage payloads from clean official checkpoints across model families. Moving a shallow guardrail circuit out of cold experts into active, shared-expert-entangled experts evades both blind pruning and fixed-threshold spectral scanning while persisting under benign fine-tuning and incurring substantial removal cost under tested oracle-guided excision procedures, losing resistance only under trigger-bearing fine-tuning.

---


### 12. [BankGateBench: A Regulation-Grounded Benchmark for Human Escalation in Banking Agents](https://arxiv.org/abs/2612.04538)

**<font color=#1a73e8>作者：</font>** Abdalla Mohamed, Ahmed Abdelmoneim, Shahir Daya 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> LLM-based agents are being deployed in banking workflows that can act on customer accounts, from payments and disputes to mortgage servicing and fee management. Whether an action may proceed autonomously depends on applicable regulations, bank policies, requester authority, and account-specific facts. Existing benchmarks score compliance over whole tasks, focus on adversarial requests, or rely on labels from LLM annotators. They do not directly measure whether an agent identifies when an individual banking action requires human review. We introduce a pipeline that translates regulatory and policy clauses into executable rules and use it to build BankGateBench, a benchmark of 558 synthetic scenarios organized into 83 perturbation sets. The benchmark includes 65 applicable rules drawn from U.S. regulations, card-network and investor requirements, and bank policies, plus 39 non-applicable EU and UK rules as distractors. We evaluate three language models using each bank's rulebook, counting a set as solved only when every scenario in it is labeled correctly. Averaged across three runs, the best model solves 46.6% of sets. The strongest models make different errors: one misses 26.7% of actions requiring approval, while another escalates 25.5% of actions that may proceed. These results show that models perform less consistently across related cases than on individual scenarios.

---


### 13. [Hyenas: Scalable Repository-Wide Vulnerability Discovery with Coordinated Agents](https://arxiv.org/abs/2612.04546)

**<font color=#1a73e8>作者：</font>** HyungSeok Han, Dongkwan Kim, Eunsoo Kim 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Agentic systems based on large language models (LLMs) have shown promise in vulnerability discovery. Extending them to entire repositories, however, requires examining code from multiple security perspectives, which raises three questions: which auditors to run on which code, how to provide the program context each audit requires, and how to divide limited resources between auditing more code and validating vulnerability candidates. We present Hyenas, an agentic system for repository-wide vulnerability discovery with four stages: Prepare collects the audit scope, threat model, and historical vulnerabilities; Scan discovers vulnerability candidates; and Validate and Prove support them with static and dynamic validation, respectively. In Scan, Hyenas selects complementary auditors for each function and tracks their analyses with function-auditor audit units. Before auditing, code enrichment constructs the cross-function context of each function once and shares it with all auditors and Validate, letting each focus on its own role without reconstructing it. Hyenas interleaves the tasks of this Scan-Validate-Prove funnel by priority to balance auditing more code against validating candidates. We integrated Hyenas into the Windows CI/CD pipeline and applied it to open-source projects, including the Linux kernel. Hyenas discovered previously unknown vulnerabilities that have been assigned 266 CVEs, 73.7% of which are rated critical or high. Hyenas also achieved a 91% success rate on CyberGym and ranked first on the leaderboard as of August 2026.

---


### 14. [What Standard Evaluation Misses in Small-Model RLVR: Evidence from 30 Countdown Training Runs](https://arxiv.org/abs/2612.04560)

**<font color=#1a73e8>作者：</font>** Yongsheng Lian  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Reinforcement learning with verifiable rewards (RLVR) is usually evaluated by validation accuracy and standard-prompt benchmarks. We test what these measures miss in 30 Countdown runs of Qwen2.5-1.5B-Instruct: ten seeds each of PPO, GRPO, and DAPO-style training (GRPO with a wider upper clip). Mean Countdown accuracy rose from below 5 percent before training to between 36.9 and 40.4 percent, but runs of one method differed by up to 52 percentage points. Eighteen runs shortened their responses early and averaged 26 percentage points below the others. Seven developed a late entropy explosion with degenerate training samples, yet three retained high accuracy under other decoding settings. Early-short and other checkpoints scored 66.5 percent and 73.3 percent on standard-prompt GSM8K but 16.1 percent and 65.3 percent with the training prompt. Large strict GSM8K gains mainly reflected formatting: flexible accuracy did not rise, and a format instruction alone produced a similar strict gain in the base model. Finally, 22 of 30 checkpoints solved fewer MATH-500 problems within 64 attempts than the base model in any of five sampling runs, including checkpoints with similar single-attempt accuracy. These finite-budget results do not establish loss of underlying capability. Evaluations should report run-to-run variation, inspect training samples, separate formatting from correctness, and test both prompt robustness and repeated-sampling coverage

---


### 15. [SPRINT: Scalable Private Retrieval with Indexed Neighbor Trees](https://arxiv.org/abs/2612.04567)

**<font color=#1a73e8>作者：</font>** Xuefeng Xu, Graham Cormode, Hakan Ferhatosmanoglu  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Vector search is a core operation in systems for recommendation and retrieval-augmented generation, but query embeddings can reveal sensitive information. Private vector search must hide not only the query itself but also the data-dependent search path, while keeping retrieval accurate and affordable at scale. Existing private vector search methods either incur high server-side computation, require many rounds of client-server interaction, or suffer from poor retrieval quality. We present SPRINT, a private-search framework that treats search as a sequence of fixed-size retrieval steps: the server privately returns candidates, while the client scores them and chooses what to explore next. This separation lets the client make query-dependent search decisions without exposing them to the server. SPRINT realizes this design with a balanced hierarchy whose levels can be retrieved independently using private information retrieval (PIR), with sibling vectors packed to reduce PIR work. The hierarchy supports progressive results and a tunable logarithmic number of rounds, while total server-side computation is sublinear in the database size, without an additional multiplicative dependence on the number of rounds. SPRINT also shares retrieved candidates across a batch of queries, reducing amortized server computation. Experiments on real-world datasets show significantly improved accuracy-efficiency trade-offs over existing methods and substantial benefits from batched query processing.

---


### 16. [Does Multi-Agent Debate Beat Sampling? Correction, Dependence and Measurement Error](https://arxiv.org/abs/2612.04570)

**<font color=#1a73e8>作者：</font>** Yongsheng Lian  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Multi-agent debate lets language models exchange and revise solutions, but studies disagree on whether it beats independent sampling. We re-run four published pipelines and conduct new controlled experiments with six open-weight models on four reasoning benchmarks. We compare debate with equal-call sampling and matched private revision, then decompose each effect into correction of individual answers, loss of voting benefit through convergence, a smaller final vote and scoring error. In our re-runs, evaluation details materially change the conclusions drawn from earlier debate studies. A validated answer-reading procedure removes an apparent Debate-or-Vote decline because the released parser misses answer formats that become more common across rounds, while fixing seed and chat-template errors turns an apparent DMAD gain into a 3.9-point loss. In our controlled experiments, debate beats equal-call sampling only for Qwen3.8 on MATH at a 4,096-token limit, by 3.1 points. It does not beat matched private revision. Doubling Qwen3.8's token limit reduces its debate advantage to 0.5 points. Qwen2.5 loses significantly on MATH, and no detectable gain appears on MMLU-Pro or SuperGPQA. The decomposition explains this mixed pattern: revision can improve individual answers, but interaction makes them more dependent and erodes the value of voting. One-step reviews show that weaker models often adopt correct answers from stronger peers, whereas Qwen3.8 resists wrong weaker peers. A bridge analysis developed after the main experiments finds that generic plurality adoption reproduces convergence in every setting and the full debate effect in five of eight; the main exception is Qwen3.8 on MATH, whose correction occurs largely without a correct peer. Useful debate therefore requires truth-sensitive peer evidence without premature agreement.

---


### 17. [TURF: Outcome-Grounded Uncertainty Quantification for Tool-Interacting LLM Agents](https://arxiv.org/abs/2612.04571)

**<font color=#1a73e8>作者：</font>** Tianhao Wang, Yuzhe Ou, Feng Chen  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> An LLM agent can report success even when a database update, shell command, or online purchase falls short of the user's request. We introduce TURF (Trajectory Uncertainty via Risk Fusion), a training-free method for ranking the failure risk of aggregated task results. TURF combines two complementary signals from repeated tool-use rollouts of the same task: dispersion across observable execution outcomes and semantic disagreement among final responses or execution summaries. To accommodate different compute budgets, TURF supports two sampling policies: TURF-Fixed scores a prescribed number of executions, whereas TURF-Adaptive uses a Bayesian stopping rule to halt early when subsequent executions consistently agree with the first. We evaluate TURF on 6,854 matched task-setting records across four tool-use environments, three LLM backbones, and three seeds. Averaged over the six rollout budgets shared by all 15 baselines (2, 3, 4, 6, 8, and 12 rollouts), TURF-Fixed exceeds SGD by 5.14 percentage points in AUROC and 2.94 percentage points in AUPR. SGD has the highest mean AUROC and AUPR among the baselines over these budgets. In replay at a cap of 16 trajectories, TURF-Adaptive inspects 24.00 percent fewer rollouts than TURF-Fixed at the same cap; its AUROC and AUPR point estimates are lower by 0.56 and 0.28 percentage points, respectively. Together, these results highlight the complementary value of observable execution outcomes and semantic disagreement for uncertainty quantification in tool-interacting LLM agents.

---


### 18. [The Curious Case of Character.Ai! Design Intent, Situated Use, and the Talking Machine: An HCI Perspective](https://arxiv.org/abs/2612.04575)

**<font color=#1a73e8>作者：</font>** Shivam Shukla  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Conversational agents have long invited people to treat them as social others. Weizenbaum observed this with ELIZA in the 1960s, and the Computers Are Social Actors paradigm later showed that people apply social rules to computers even when they know they are machines. Large language models have made this tendency far easier to evoke, and far cheaper to sustain at scale. this http URL is a platform on which users converse with and create large language model (LLM)-driven "characters." This paper examines the platform as a designed artifact and asks how three things relate: 1) the intentions of its designers, 2) the users its interface assumes, and 3) the ways users actually use it. Drawing on the founders' public statements, the company's own technical reporting, empirical research on its users, and the litigation that followed the suicide of a 14-year-old user, Sewell Setzer III, I trace how a system presented as entertainment came to function, for many users, as a source of companionship and emotional support. I identify three tensions: 1) between stated purpose and situated use, 2) between the user inscribed in the interface and the interaction the interface invites, and 3) between the designers' own research knowledge and their product choices. I argue that these tensions are predictable outcomes of designing for anthropomorphic engagement rather than incidental failures, and I close with a few implications for HCI research on companion-like AI.

---


### 19. [Architectural Limits on Working Memory Make LLMs More Human-Like](https://arxiv.org/abs/2612.04579)

**<font color=#1a73e8>作者：</font>** Samuel Joseph Amouyal, Aya Meltzer-Asscher, Jonathan Berant  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) consistently outperform humans on tasks that strain working memory, a gap commonly attributed to their far larger working memory capacity. To test this hypothesis, we apply interventions to components of the LLM architecture that target working memory: reducing the hidden dimension to limit storage, and pruning attention heads to limit processing. On classic working memory tasks, both interventions reduce performance significantly, compared to a control intervention. On sentence comprehension tasks, attention head pruning selectively impairs comprehension of sentences that strain working memory, relative to sentences that are difficult for reasons unrelated to working memory, and relative to reducing the hidden dimension and our control intervention. We collect new human comprehension data and show that head pruning brings model comprehension accuracy closer to humans, but none of our interventions significantly improves the ability to predict human reading times.

---


### 20. [A Game-Integrated On-Device Gaming Assistant](https://arxiv.org/abs/2612.04595)

**<font color=#1a73e8>作者：</font>** Dominik Jeurissen, Ji-Eun Lee, Ram Rangan 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Strategy games layer many complex, interconnected mechanics, resulting in steep learning curves for new players. Traditional onboarding approaches can alleviate some of these learning barriers, but they are often static and expensive to maintain as the game evolves. Recent third-party game assistants aim to provide more dynamic assistance. However, they often rely on expensive vision models and tend to depend on community sources of unverified accuracy. To address these limitations, we propose an on-device game assistant that reads game state directly from the engine, draws on developer-authored documentation, and runs locally to keep query cost low. We present an agentic architecture in which a small on-device LLM iteratively plans, queries, and refines its response using two tools: a hybrid retrieval pipeline over preprocessed game data and a game state retrieval tool for querying dynamic game data. We discuss how we implemented the architecture for the turn-based portion of Total War: Pharaoh. We evaluate the resulting agent on 336 questions covering static game knowledge, game-state reasoning, multi-turn conversations, and out-of-scope guardrails and show that our full system outperforms ablations across most categories.

---


### 21. [AudioAgentBench: Evaluating Multi-Turn Voice Agents on Real-World Tasks](https://arxiv.org/abs/2612.04598)

**<font color=#1a73e8>作者：</font>** Gardenia Liu, Yi-Hao Peng, Kamryn Ohly 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Realtime voice agents increasingly support appointment scheduling, grocery orders, and event planning. Reliable deployment requires accurate listening, grounded tool use, state tracking, knowledge base access, and recovery from user corrections. Existing benchmarks often score final database state or per-call tool accuracy, obscuring cascading errors. We introduce AudioAgentBench, a fixed-trace benchmark with six multi-turn tasks, 221 turns of prerecorded audio, golden tool calls, tool schemas, knowledge bases, and matched TTS and human-recorded variants. Fixed audio traces enable reproducible turn-level evaluation across tool use, state tracking, ambiguity handling, knowledge grounding, and instruction following. An LLM judge compares model outputs against golden tool calls, task state, and knowledge bases, using realignment and penalty absorption to avoid double-counting cascading errors. We evaluate seven realtime voice agent systems across 420 continuous session runs. The top model achieves an 80.3% average pass rate, but the top four models have overlapping 95% confidence intervals, and no model leads on more than two tasks. Across 408 runs and 14,907 judged turns, tool use accuracy on action-bearing turns peaks at 61.4% and drops to 32.3% on a confusable-name scheduling task. Errors cascade by up to 3.15x in stateful tasks, and tool use accuracy on a 30-turn grocery task falls by 40.5 percentage points between halves. Scoring only action-bearing turns reduces apparent tool use accuracy by 22-44 percentage points across models. Additional text/ASR and open-weight audio baselines also exhibit an action bottleneck. AudioAgentBench identifies action, state, and recovery failures that final success metrics obscure.

---


### 22. [The Agent Amendments: Repairing exams for trustworthy evaluation](https://arxiv.org/abs/2612.04609)

**<font color=#1a73e8>作者：</font>** Matthew Hull, Alex Greenhalgh, Jonathan Bodea 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Rapid LLM releases have created an urgent need for specialized benchmarks to outpace model capabilities that have saturated older tests. To meet this need, recent benchmarks such as Agents' Last Exam (ALE) test multi-step reasoning, agentic tool use, long-context windows, and real-world coding and safety constraints within complex self-contained task completion pipelines. While existing benchmark audits typically target single pipeline components (e.g., only grader, or environment), we discover that pipeline flaws can span multiple components. We introduce the Agent Amendments, repairing hidden flaws uncovered on all components in the task pipeline that skew benchmark results and undermine trust, such as errors erasing context during compaction, causing agents to forget progress; and allowing agents to access the internet when a task disallows it. These repairs lift models' ALE benchmark scores, and significantly boosted some smaller models'. Qwen3.8-27B sees a dramatic 8.4 percentage points gain (scoring 67.4\\%) for Linux tasks run on the ALE-Claw harness, reaching the GPT-6.1 Terra frontier model's (67.8\\%). Consequently, our discoveries and results reshape perceptions of model capabilities.

---


### 23. [Is an AI Agent a Medical Reader? A Controlled Human-Agent Annotation Study for Medical Image Segmentation](https://arxiv.org/abs/2612.04626)

**<font color=#1a73e8>作者：</font>** Lorenzo Borghi, Federico Bolelli  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> General-purpose AI agents can now operate interactive segmentation models: they inspect rendered views, place prompts, and refine the segmentation. Whether an agent can replace a human annotator remains unclear: agents have only been scored against reference masks, on a few dozen targets, without comparison to experts performing the same task. We present Yggdrasil, an open-source annotation platform that registers AI agents alongside human annotators, and use it for a controlled reader study: eight agents and 4 expert annotators segment the same scans with the same interactive model, guidelines, tools and instrumentation. The agents read 360 scans and 30 video clips, 947 targets in CT, cone-beam CT, MRI, and laparoscopic video. Four findings follow. (i) The best agent, GPT-6.1 Sol, comes closest to the human readers on the scans they annotated from scratch (0.669 vs. 0.716 Dice; its agreement with them is 89% of their agreement with each other), and on 4 of 12 structures it is as accurate as the readers and agrees with them as closely as they agree with each other. (ii) Agents differ mainly in finding structures: the first prompt an agent places lands on the target for 37-78% of targets, and on the targets every agent finds, the best three agents reach 0.87 Dice and the others 0.79-0.85. (iii) Agent confidence predicts segmentation accuracy (Spearman's $\rho$ between confidence and Dice up to 0.72); masks rated 4-5 of 5 are as accurate as the readers', and if humans redo only the remaining targets, the labels reach human accuracy with 30% less human time. (iv) Agent labels are useful: correcting them takes 0.63 of the time needed to annotate from scratch, and on easy and medium structures a network trained on them alone outperforms one trained on expert labels for a quarter of the scans. A mask costs 0.18 dollars. We release the platform at this https URL.

---


### 24. [Agentic Aerospace Engineering Design Case Study Using GenAI Workbench](https://arxiv.org/abs/2612.04639)

**<font color=#1a73e8>作者：</font>** H. Sinan Bank, Daniel R. Herber  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language model (LLM) agents that revise engineering designs are evaluated against simulators, yet scores rarely state the task demand measured or the budget spent. This paper presents the GenAI Workbench (GAIW), in which planner, generator, critic, and runner roles carry out three separately scored tasks on rocket designs, namely unaided apogee prediction, design generation, and repair of a seeded stability failure, with all simulation delegated to the RocketPy flight simulator. Six open-weight model configurations were evaluated on 66 tasks under independently varied LLM-token and simulator-call budgets, for 5,940 runs in total. First, when asked for the number before any working, five configurations show no clear pass-rate advantage over a constant guess in apogee prediction under a 10% tolerance. One reasoning model passes 34 of 66 runs at about 35,000 tokens per prediction. Second, the 72-billion-parameter model ends 51 of 66 generation runs with a passing design, but the generation task definition left the drag coefficients to the model, a gap that was found by auditing every accepted design. On re-simulation with the task's drag, 16 of those 51 designs still pass, against 6 of its 66 first proposals. Repair, which drag does not affect, passes in 65 of 66 runs. Third, rankings depend on the token budget under fixed thinking allowances. Fourth, the smallest model and a 4-bit export submit rockets assembled in reverse in most generation simulator calls. Measured tokens, simulator calls, and GPU energy are reported.

---


### 25. [GenWebSec: Adaptive Web Application Firewall Hardening with Co-Evolving LLM Attack and Defense Agents](https://arxiv.org/abs/2612.04641)

**<font color=#1a73e8>作者：</font>** Vahid Babaey, Arun Ravindran  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) enable attackers to rapidly generate and adapt exploit payloads in response to defensive updates, outpacing manual web application firewall (WAF) rule maintenance. Evaluating automated defenses solely against static attack corpora leaves open whether synthesized rules remain compact and effective when attackers adapt. We present GenWebSec, an execution-grounded framework that pairs LLM attack and defense agents in a closed WAF hardening loop. Generated exploits are validated through live application execution and WAF replay; the defender then synthesizes rules individually or in groups under coverage-checked admission and strict benign false-positive bounds before renewed attack search challenges the updated defense. Across six custom SQL injection (SQLi) and cross-site scripting (XSS) targets protected by ModSecurity WAF with OWASP Core Rule Set (CRS) 4.29.0, 78.0-99.6% of application-valid payloads bypassed CRS, and every confirmed bypass also evaded Coraza and BunkerWeb WAFs under the same ruleset. On matched fixed corpora, grouped synthesis reduced median rule counts from 93.5-297 (per-payload) to 1-3 per page while blocking 99.6-100% of bypasses. Under iterative adaptive hardening, renewed search found post-update bypasses in 19 of 60 runs, yet grouped hardening converged to a median of one rule per run (range 1-4), blocked 2,420 of 2,421 in-loop bypasses, and kept mean added false positives at or below 0.28%. Frozen rules generalized across attack models (blocking 96.3-100% of attacks from a different LLM) and transferred unchanged to unseen applications (bWAPP and OWASP Juice Shop), blocking 89.4-94.9% of SQLi and 97.6-97.7% of XSS bypasses (on bWAPP) with zero added false positives on external benign traffic.

---


### 26. [Separating Injection Presence from Executor Compromise in Residual-Stream Probes of Multi-Agent LLM Pipelines](https://arxiv.org/abs/2612.04649)

**<font color=#1a73e8>作者：</font>** Mariame Diabate, Oudoum Ali Houmed, Eyiara Oladipo 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Indirect prompt injections pose a security risk due to their ability to enter an agent's context and propagate between agents, resulting in unauthorized tool calls. We argue that presence, propagation, and execution constitute distinct attack phases. Existing attack-success metrics fail to distinguish among these phases and may therefore be misleading. This work tests whether a probe that identifies the presence of an injection reliably predicts execution. We conduct a factorial analysis of Qwen3-32B in a pipeline consisting of a planner, worker, and executor, using a simulated tool, covering 108 injected trajectories drawn from 27 documents, alongside matched clean trajectories. A third hop cuts execution roughly threefold in Qwen3-32B without diminishing propagation. The executor does not receive the injected document, yet a supervised residual-stream probe at the executor reliably detects injections (AUROC 0.91 to 0.94), though performance declines with delegation depth. However, detecting an injection is not the same as predicting whether the injection will be executed. Design factors alone predict which propagated injections are executed (AUROC = 0.898), and addition of the probe only slightly improves this (0.914). A stress test of 1,296 trajectories across three models (Qwen3-32B, Qwen3.5-27B, and Qwen3.5-9B) confirms that greater delegation depth and the removal of authority cues lower execution in every model. The extent to which model activations provide information beyond the experimental conditions varies across models, suggesting that probe-based monitors should be evaluated on their ability to predict unauthorized actions rather than solely on their ability to detect injections.

---


### 27. [PixelProof: Visual Question Generation through Forward-Inverse Agreement](https://arxiv.org/abs/2612.04657)

**<font color=#1a73e8>作者：</font>** Mohammad Reza Taesiri, Brandon Collins, Logan Bolton 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> From pre-training on human-written tokens to reinforcement learning on verifiable rewards (RLVR), obtaining cheaply verifiable data is the fuel for current large language models. RLVR often works in mathematics and similar domains because the labels are verifiable by construction and establish a strong self-supervision loop that bootstraps model capabilities. Constructing this loop outside math domains, especially in vision, is an interesting open challenge. We introduce PixelProof, a method that takes human-input prompts and automatically synthesizes novel visual-question images via Python where labels are verifiable by the generation loop itself (without human supervision). That is, PixelProof parameterizes a set of questions by 3 Python programs: (1) a Forward program that translates scene specifications into an expected answer; (2) a Renderer that renders an image from a specification; and (3) an Inverse program that progressively transforms the input image using image processing tools to derive its own verification answer independently. Comparing the answers between the Forward (what is designed) vs. Inverse programs (what is observed) self-supervises the generation. Generation can be steered toward (a) a human-defined topic, e.g., music; (b) where in the image the answer's evidence lies; and (c) harder questions. As an initial demonstration of PixelProof, five coding agents working across nine visual reasoning directions produced over 2,400 verified question worlds (over 850,000 image--question pairs). Fine-tuning three open-weight models on the newly generated questions improves their performance on held-out questions by an average of +10.7 points, and by +1.3 points on average across 15 external benchmarks. PixelProof is a promising paradigm for automatically synthesizing visual questions for evaluating and training vision--language models.

---


### 28. [Confidence-Driven Incremental Modality Selection for Efficient Inference with Large Multimodal Models](https://arxiv.org/abs/2612.04662)

**<font color=#1a73e8>作者：</font>** Md Ibrahim Ibne Alam, Parikshit Ram, Koushik Kar 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> The performance of Large Multimodal Models (LMMs) remains inconsistent across data domains and model architectures, with no single model demonstrating clear superiority. Furthermore, the integration of modality-specific encoders (e.g., vision encoders) makes transformer-based multimodal models computationally expensive and prone to high inference latency. Interestingly, many LMMs exhibit strong performance even when operating solely on textual inputs, particularly in tasks where text carries substantial information. Motivated by this observation, we propose a cost-aware, incremental modality selection framework that adaptively determines when to incorporate higher-cost modalities. The approach begins with a low-cost input (text) and adds the costlier modality (the image) only when necessary. Central to our method is the use of model-derived next-token probabilities to assess prediction confidence: if the model is sufficiently confident using text alone, the prediction is accepted; otherwise, the image is incorporated to refine it. Across six classification datasets and five LMMs, a threshold learned from training data improves balanced accuracy over text+image input by 3.0% on average while reducing inference cost by 26.3%, with gains concentrated in datasets where the image adds little or hurts; in the remaining cases, the method falls back to using both modalities.

---


### 29. [Look or Wait: Dispersion-Gated Sensor Acquisition for Driving Vision-Language-Action Models](https://arxiv.org/abs/2612.04672)

**<font color=#1a73e8>作者：</font>** Cigdem Kokenoz, Alkim Domeke, Christopher Salas 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Driving vision-language-action (VLA) models commit to a trajectory from whatever sensors they are given, with no native signal that the stream is not enough. We ask whether that signal is already in the model: can its own sampling disagreement (dispersion, measured before acting) tell it when its sensors are insufficient, when to look or to wait, and which sensor to acquire? On a 10B driving VLA restricted to its forward camera, split-half dispersion predicts the committed plan's error across 768 held-out scenes (rho = +0.33) and, more usefully, where restoring the cameras pays: the camera gain grows from +0.58 to +1.49 m across dispersion quartiles. A calibrated threshold transfers to unseen clips, turning cameras on for 30% of frames while capturing 43% of the benefit; the same statistic drives deferral, closing 43% of the oracle risk-coverage gap; and a camera dose-response localizes the need to seeing further rather than wider: one added tele camera closes 86% of the late-horizon gap, two side cameras 34%. The loop replicates with LiDAR on a truncated-diffusion planner (NAVSIM), where dispersion beats the planner's own mode-based uncertainty, and two audits confirm the signal is information, not an order-statistics artifact. One statistic, read before acting, prices when to look, when to wait, and which sensor to turn on.

---


### 30. [Loop Deeper or Branch Wider? Final-Loop Mixtures for Looped Language Models](https://arxiv.org/abs/2612.04683)

**<font color=#1a73e8>作者：</font>** Jonathan Williams, Wenhao Chai, Esin Türeci 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Looped language models reuse one block of layers several times per token, thus the usual way to give them more compute is running another loop. Unfortunately, each extra loop helps less as models get deeper. Going from two to three loops lowers perplexity by 4.9% in our 150M-parameter model but by only 1.1% at 500M. We ask whether this compute is better spent branching wider than looping deeper. Our final-loop mixture runs the last loop twice in parallel, from the usual hidden state and from a learned offset of it, and mixes the two next-token predictions with a learned gate. A mixture with $L$ loops costs as much to train per token as a plain model with $L+1$ loops, so we compare the two directly, trained on the same 10B tokens of FineWeb-Edu. Across models with 150M to 500M parameters, the mixture is better in 5 of 6 in-distribution and all 6 out-of-distribution settings, and its lead grows with depth. In a control at 150M and 250M, it also beats a plain $(L+1)$-loop model grown from the same checkpoint with the same weight on its final prediction. Because its two branches run side by side, the mixture needs 14-29% less time per generated token than the deeper model at batch size one, with the same key-value cache. The mixture's gains come mostly from rare, hard-to-predict words, which lifts accuracy on language-modeling and cloze benchmarks.

---


### 31. [Papersmith: Agent Tutors and Workspace Orchestration for Researcher-Led Scientific Paper Production](https://arxiv.org/abs/2612.04686)

**<font color=#1a73e8>作者：</font>** Diego Armando Pérez-Rosero, Carlos Andrés Pérez-Aguirre, Lucas Miguel Iturriago-Salas 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Orchestration frameworks built on large language model agents now take a research idea all the way to a manuscript, often with little or no human participation. This automation turns the researcher into the reviewer of a finished draft: claims reach the text without a verifiable source, the decisions that shape the work are taken inside an opaque run, and nothing helps the researcher understand the concepts, mathematics and experiments the paper reports. This work introduces Papersmith, a workspace-orchestrated framework that supports the researcher, instead of replacing them, throughout the construction of a scientific paper, through three components. (i) Agent tutors, judges and approval gates: tutors help shape the idea, discuss the mathematics and the experimental design, and assess the researcher's understanding and the design's maturity; judges criticize each artefact; and the dashboard holds the proof of concept, the novelty decision and each proposal revision for approval. (ii) A verbatim-evidence substrate: every citation in the manuscript carries a verbatim quote that a deterministic checker locates in its ingested source. (iii) Decoupled workspace orchestration: a command-line orchestrator runs every skill of the cycle, experiments included, as a separate workspace whose product stays on disk. The validation is a qualitative experience report, with no rate measured, on two real workspaces, this paper's own and an anonymized experimental study, plus a tutor turn from a third. It shows that the 462 quotes of the paper's atlas are located verbatim in their source abstracts, that each gate decision is recorded with its rationale and date, and that a tutor turn records its hint, its question and an assessment of the researcher's understanding. Papersmith places the agents beside the researcher as tutors, keeping the researcher's understanding at the centre of paper production.

---


### 32. [Paper2Frame: Framework-Conditioned Paper-to-Code Generation with Coding Agents](https://arxiv.org/abs/2612.04688)

**<font color=#1a73e8>作者：</font>** Sungmin Kang, Seok-Ju Hahn, Zhengzhong Tu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> LLM agents can turn the algorithm from a research paper into working code. Existing paper-to-code systems generate a separate standalone repository for each algorithm, while researchers collect and run algorithms inside a shared framework for consistent evaluation and maintenance. Implementing a paper inside such a framework requires reusing the base components that the framework shares across algorithms and placing each algorithm-specific behavior at the extension point where it belongs, without changing the core code of the framework. We propose Paper2Frame, which implements an algorithm on top of a framework by determining where each element of the algorithm belongs before writing code, using a map of extension points and reusable components that it builds from the framework source. To evaluate such implementations, we propose FrameJudge, which writes grading criteria from the paper and the framework separately and grades run success, algorithm accuracy, and framework faithfulness as three separate measures. We implement and evaluate 12 papers on three frameworks in federated learning (FL), whose algorithms have a complex structure that spans clients, a server, and communication rounds. Using three models, 94--100% of Paper2Frame implementations run successfully, with algorithm scores of 0.92--0.99 and framework scores of 0.83--0.89. We compare the implementations of Paper2Frame with the official code of seven papers under the same setting, and they reach a final accuracy within 3.1% of the reference code, which indicates that Paper2Frame implements the algorithms of the papers accurately.

---


### 33. [DataSmith: Synthesizing Multilingual Instruction-Tuning Data with the Help of External Tools](https://arxiv.org/abs/2612.04691)

**<font color=#1a73e8>作者：</font>** Lester James V. Miranda, Anna Korhonen  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Synthetic data generation is a common approach for obtaining supervised finetuning (SFT) data for multilingual language models (LMs). It typically involves prompting a teacher LM to generate data across a variety of topics and user instructions. However, this approach depends entirely on the teacher's own knowledge, which is sparse or unreliable for less-resourced languages, leading to low-quality data and underperforming student models. We introduce DataSmith, a framework that treats multilingual data generation as tool-augmented research: given a seed prompt, we instruct a teacher LM to research with tools, and then generate SFT data. We ground the LM's research in tools long used in multilingual dataset creation: web access, linguistic knowledge bases, and expert systems. Our experiments across 11 languages show that models trained on DataSmith's output outperform a classic synthetic data pipeline on downstream cultural knowledge, commonsense reasoning, and knowledge-based tasks. The largest gains are in low- to mid-resource languages (+5.5 pp over the base model and +4.0 pp over the baseline pipeline). Native speakers also prefer DataSmith-generated data, rating them higher on instruction following and coherence. In addition, analysis of tool-use trajectories reveals that DataSmith invokes more tool calls and leans more on linguistic resources for less-resourced languages. Overall, our findings suggest that bridging long-standing practices in multilingual dataset creation with the tool-use capabilities of modern LMs can lead to quality synthetic data for building inclusive language technologies.

---


### 34. [BuildScale: Sense, Infer, Propagate - A Multimodal Framework for Large-Scale Building Attribute Mapping](https://arxiv.org/abs/2612.04698)

**<font color=#1a73e8>作者：</font>** Haoyan Wang, Hao Cheng, Xishun Liao  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Building-level semantic attributes are essential for urban analysis, but existing labels remain sparse, limiting conventional supervised learning. Vision--language models (VLMs) can infer building attributes from imagery, yet exhaustive inference is costly and naive propagation can amplify labeling errors. We introduce BuildScale, a reliability-aware sparse-to-dense framework that uses VLM predictions as selective supervision for large-scale building attribute mapping. BuildScale estimates the correctness of street-view VLM predictions using a learned reliability model that combines answer-space confidence, overhead imagery support, and OpenStreetMap priors. Trained on a small human-audited set, the model selects trustworthy non-residential pseudo-labels for a hierarchical geospatial classifier, while broader VLM supervision supports residential/non-residential discrimination. At inference, valid street-view VLM predictions are retained, while a lightweight geospatial model predicts buildings without usable street-view observations. Across seven spatially held-out areas in Orange County, Florida, BuildScale achieves a building-function macro-F1 of 0.536 on 5,479 expert-annotated buildings, outperforming naive pseudo-label propagation (0.464), exhaustive VLM inference (0.428), and OSM-only learning (0.364). Sparse-to-dense floor-count estimation further achieves a Spearman correlation of 0.550 with LiDAR-derived height for buildings without street-view imagery. We release a multi-source building dataset and benchmark with aligned imagery, geographic attributes, reference annotations, and a common evaluation protocol. Source code: this https URL.

---


### 35. [Designing Victim Personas for Anti-Social Behaviour Practitioner Training: A Multi-Factorial LLM Embodiment Framework](https://arxiv.org/abs/2612.04711)

**<font color=#1a73e8>作者：</font>** 1-Rachel Hill, 2-Tom Owen, 3-Julian Hough 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Artificial Intelligence (AI) is increasingly adopted within UK public sector governance, yet technological innovation within Anti-Social Behaviour (ASB) intervention and practitioner training remains limited. This work presents the Complex Persona Embodiment Framework (CPEF), a multi-factorial framework built using existing research on LLM embodied tone, ASB forms, and psychological theory, designed to create complex LLM persona embodiment for practitioner training. The work further presents a pilot study that tested Claude's Haiku 4.5 model was able to understand and embody CPEF, but iterative prompt and system engineering was required to improve conversational pacing, immersion, and contextual appropriateness, demonstrated through interaction excerpts. CPEF opens the possibility for complex persona embodiment in ASB victim simulation training settings.

---


### 36. [Beyond the Current Prediction: Tracking Decoding Trajectories for Object Hallucination Detection in LVLMs](https://arxiv.org/abs/2612.04714)

**<font color=#1a73e8>作者：</font>** Wenjie Zhao, Jia Li, Ruiyu Mao 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Large vision-language models (LVLMs) can confidently generate objects that are plausible under the generated context but absent from the image. Since LVLMs generate text token by token, the text that has already been generated can affect which object appears next. A hallucinated object can therefore follow naturally from the preceding text, even though no such object appears in the image. Existing object hallucination detectors use different signals, but they compute these signals only when the object is generated. However, the model may have generated the preceding text with high confidence, or it may have picked one of several plausible options. Later decoding only sees the generated tokens themselves, so the earlier hesitation of the model is no longer visible. In this paper, we propose History-Aware Risk Tracking (HART), a simple training-free method that tracks the prediction uncertainty throughout generation for object hallucination detection. We use the negative log-likelihood of each generated token as a measure of prediction uncertainty. HART scores each generated object with the uncertainty of its current prediction and the uncertainty accumulated over the preceding steps. It operates directly on token probabilities and requires no additional training, auxiliary generation, or internal model representations. Experiments across multiple LVLMs on MSCOCO, Pascal VOC, and Objects365 show that incorporating the decoding history improves over current-step scoring and achieves strong performance compared with existing training-free methods.

---


### 37. [A Neuro-Symbolic Framework for Knowledge Graph Construction from Text](https://arxiv.org/abs/2612.04731)

**<font color=#1a73e8>作者：</font>** Gandharva Naveen, Abdulsobur Oyewale, Ronit Banerjee 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large Language Models have recently shown to be able to generate fluent and consistent triples from text. However, the Knowledge Graph Construction task remains challenging with an underlying ontology and knowledge graph. In this paper, we present the Neural Extraction Framework (NEF), a hybrid neuro-symbolic pipeline for extracting grounded RDF triples from unstructured text. NEF decomposes the task into four stages: LLM-based triple extraction, deterministic entity linking through a surface-form index, embedding-based predicate retrieval over the ontology, and an ontology-aware disambiguation step that selects the final grounded triple from validated candidates. We evaluate NEF on the DBpedia-WebNLG task from the Text2KGBench benchmark, where it achieves a macro F1 of 0.628, outperforming the matched GPT-4o six-shot baseline as well as all the other systems considered in our comparison. By combining relevant few-shot retrieval, symbolic grounding, and bounded self-correction, our approach yields a practical and reproducible architecture for knowledge graph augmentation.

---


### 38. [EgoPVA: When and Where Must We Look? Benchmarking Precise Visual Attention on Egocentric AI Glasses](https://arxiv.org/abs/2612.04747)

**<font color=#1a73e8>作者：</font>** Yuhong Zhang, Ye Tian, Guanhua Chen 等 15 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Many everyday actions, such as inserting a key or threading a needle, succeed only if the wearer looks closely at one small target at the right moment. Existing egocentric datasets annotate actions, gaze, and intent, but none marks when and where such close looking is needed. We call these moments precise visual attention (PVA) events. EgoPVA contains 220 recordings (23.9 h): our own recordings of scripted tasks in four scenes (an office, an electrical engineering bench, a biochemistry wet lab, and a gym) and annotated recordings from Aria Everyday Activities (AEA). Each recording has synchronized egocentric video, inertial measurement unit (IMU), and gaze streams from Meta Project Aria AI glasses, and our recordings add simultaneous mobile electroencephalography (EEG). Each PVA event is annotated with its temporal boundaries and a tight bounding box around the target, whose center is the task-critical image coordinate. The benchmark has three tasks: (1) deciding, from the video clip of a candidate PVA event, whether the wearer's action requires precise visual attention; (2) localizing, in the same clip, the image coordinate of the small PVA target; and (3) classifying PVA and non-PVA intervals from EEG. We evaluate eight open-source and two closed-source vision-language models on the first two tasks. Without task-specific training, most open models fail to beat a trivial baseline that marks every clip as PVA, and they locate the target poorly; fine-tuning one on EgoPVA raises its accuracy from 67.2% to 87.2% and puts 71% of its predicted targets within 5% of the image width (26% before). We present two downstream applications of EgoPVA: implicit eye-tracking calibration for egocentric AI glasses, where each detected PVA event provides a pseudo-calibration target, and EEG-based PVA classification toward brain-computer interfaces that sense when the wearer needs precise vision.

---


### 39. [QS-Graph: Query-Shot Augmentation and Graph Hyperlink Expansion for Large-Scale Tool Retrieval](https://arxiv.org/abs/2612.04768)

**<font color=#1a73e8>作者：</font>** Zhoucai Tang, Xiangpeng Li, Yuan Su 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large language model (LLM)-based agents increasingly rely on external tools to solve complex tasks, making accurate tool retrieval from large-scale repositories essential. Existing retrieval methods, however, face two key limitations: the semantic mismatch between user queries and tool documents, and the failure to exploit structural dependencies among tools. We introduce QS-Graph, a training-free framework that addresses both limitations. Query-Shot Augmentation adaptively groups example queries into document-anchored intent prototypes, preserving diverse ways in which a tool may be requested. Graph Hyperlink Expansion aggregates these prototypes into a tool-level representation, propagates it over hierarchical and collaborative relations, and injects the resulting structural residual into each prototype. Both enrichment operations are performed at index time, so online retrieval requires only one query encoding, vector search, and lightweight prototype aggregation, without LLM calls or graph traversal. Using query-shots sampled from historical queries, QS-Graph achieves performance competitive with the supervised state of the art on ToolBench without fine-tuning the embedding model. Furthermore, using only synthetic query-shots, QS-Graph outperforms existing baselines across the Web, Code, and Customized domains in ToolRex.

---


### 40. [PsyCogSim: Creating and Evaluating Psychiatry Interview Transcript Generation using Cognitive Model based Synthetic Patient Simulation](https://arxiv.org/abs/2612.04775)

**<font color=#1a73e8>作者：</font>** Akshaj Sachdeva, Jeffrey LeDue, Federico Bolanos 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large Language Model (LLM) based simulated patients can scale psychiatric interview research and training, but many lack stable psychological mechanisms across turns. We present PsyCogSim, a multi-agent synthetic psychiatric interview system that uses a cognitive behavioral therapy (CBT)-informed cognitive model. The cognitive model guides emotional appraisal, disclosure, avoidance, defensiveness, coping, and interpersonal sensitivity. We generate matched transcripts with and without the cognitive-model (CM) conditioning from identical patient profiles and evaluate them across 11 ordinal dimensions, including relational integration, developmental linkage, embodied affect, and functional specificity using LLM judges. We fit cumulative link mixed models, accounting for patient profile clustering, evaluation temperature, and transcript length. CM conditioning was associated with better ordinal ratings as per our pre-defined evaluation rubric in 10 of 11 dimensions, with estimated odds ratios ranging from 1.78 to 15.29 (median: 2.94). Transcript length showed small associations with ratings in 10 of 11 dimensions, with odds ratios ranging from 0.98 to 1.06. We benchmarked PsyCogSim against Carl Rogers psychotherapy transcripts, PsyCo Diagnosis synthetic transcripts, and National Public Radio transcripts. PsyCogSim yielded mixed results against Carl Rogers' transcripts: higher ratings in 2 of 11 dimensions, lower in 4, and no significant difference in 5. PsyCogSim received higher ratings than PsyCo Diagnosis transcripts in all 11 dimensions and higher ratings than generalist NPR transcripts in 9 of 11 dimensions. Findings suggest that CBT-informed cognitive formulations can increase the psychological coherence and depth of multi-turn synthetic psychiatric interviews. Given the reliance on LLM judges and small comparator samples, independent validation by clinical raters is needed.

---


### 41. [Chain-of-Multimodal-Thought: Interleaved Textual and Latent Visual Reasoning](https://arxiv.org/abs/2612.04778)

**<font color=#1a73e8>作者：</font>** Bomin Wei, Junwei Yu, Yiming Qin 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Textual chain-of-thought (CoT) helps language models solve complex problems through intermediate reasoning steps expressed in words, but visual details such as depth and object boundaries are difficult to describe precisely in text. Latent visual CoT can encode these details in continuous visual tokens, though gains in perception can come at the cost of analytical reasoning. We introduce Chain-of-Multimodal-Thought (CoMT), which interleaves free-form text with continuous visual thoughts to improve perceptual reasoning while preserving the analytical strengths of textual CoT. The model begins with a visual summary of the scene and generates object-level visual latents as it refers to individual objects in the text. During supervised warm-up, we distill knowledge from three frozen vision experts into these latents. DINOv2 and Depth Anything V2 supervise scene semantics and depth, respectively, while SAM 3 provides instance-level supervision for localizing individual objects. To encourage the model to use its visual latents, we block direct attention from text tokens to image patches on a random subset of warm-up examples. We then post-train CoMT with reinforcement learning (RL). The sequence-level reward includes depth and object-grounding terms only for correctly answered natural-image questions, while on-policy distillation from a text-only teacher guides the textual reasoning steps on math and chart questions. Across 16 multimodal benchmarks, CoMT outperforms CoVT-4B by 4.8 points on average. Compared with Vero, a text-only RL baseline trained from the same base model on the same RL data, CoMT improves average accuracy on perception-centric benchmarks by 2.0 points and maintains comparable average scores on text reasoning-centric benchmarks.

---


### 42. [Models, but Not Humans, Show a Hand Bias in Gaze Target Estimation](https://arxiv.org/abs/2612.04780)

**<font color=#1a73e8>作者：</font>** Srijita Karmakar, Ziqi Wen, Miguel P. Eckstein  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Gaze target estimation predicts where a person in an image is looking. Existing models are trained and evaluated on natural images wherein people's hands often touch or hold their gaze targets. We reveal that many of these models predict the person's hand rather than the true gaze target, whether or not the hand holds an object, a bias human observers do not share. Using a controlled set of 52 photographs of real scenes that separate the hand from the gaze target by construction, we compare ten models across dedicated gaze target estimation architectures and general-purpose vision-language models, against 225 human observers. Humans chose the hand in only 0.7% of the photographs they judged (5,850 judgments), whereas models chose it in up to 63% of photographs. Digitally removing the hand reduced hand predictions by 13 to 31 percentage points in six of the ten models, and every gaze target estimation model placed less of its heatmap on the hand, even when the hand held nothing. The hand itself thus attracts these predictions. Using over 5,600 controlled image manipulations, we show that a hand moved into the scene pulls every gaze target estimation model's prediction, increasingly as it enters the person's line of sight, and that seven of eight models prefer hands over equally salient objects. Removing the training images whose gaze target is in or near the hand reduces the hand bias of Gaze-LLE from 63% to 38% at little cost to benchmark accuracy, and that of a second architecture, ViTGaze, from 40% to 19%, whereas removing as many random images does not. Accuracy on the GazeFollow benchmark is not significantly correlated with this bias on our controlled dataset. Our dataset and counterfactual manipulations provide a direct test of this bias that standard benchmarks miss. Code, human data and a hand-bias test for gaze models: this https URL

---


### 43. [MLLM-Edit: Benchmarking Image Forgery Detection and Localization under MLLM-based Editing](https://arxiv.org/abs/2612.04811)

**<font color=#1a73e8>作者：</font>** Zeqin Yu, Ye Tian, Jian Zhang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multimodal large language models (MLLMs) enable prompt-driven image editing, introducing a new challenge for image forgery detection and localization (IFDL). Unlike traditional or mask-guided editing, MLLM-based editing may re-synthesize both tampered and non-tampered regions, weakening the correspondence between tampering regions and pixel-level forensic discrepancies. To study this emerging paradigm, we introduce MLLM-Edit, a large-scale benchmark comprising over 240k tampered images with image-level and pixel-level annotations. MLLM-Edit is constructed through a structured pipeline that combines diverse real-image collection, human-like prompt design, multi-source MLLM-based editing, and semi-automatic mask annotation. Specifically, we collect natural and text images from 30 sources, formulate prompts with target content, tampering type, and consistency constraints, generate forgeries using 18 representative open-source and closed-source MLLM-based editors, and obtain pixel-level tampering masks through a semi-automatic annotation pipeline. We further establish four evaluation protocols covering traditional editing, mask-guided editing, fully synthetic generation, and MLLM-based editing. Experiments show that existing IFDL methods degrade substantially on MLLM-based forgeries, especially in pixel-level localization, highlighting the need for dedicated benchmarks and this http URL project page is available at this https URL.

---


### 44. [DStreamer: Acceptance-Aligned Diffusion Streaming for High-Throughput Serving and Online RLVR](https://arxiv.org/abs/2612.04814)

**<font color=#1a73e8>作者：</font>** Nikhil Bhendawade, Chris Bartels, Lokesh Boominathan 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Long-form generation is increasingly the dominant cost in high-throughput LLM serving and online reinforcement learning with verifiable rewards (RLVR). Speculative decoding increases token progress per target-model invocation by verifying multiple proposals in parallel, but at throughput-oriented batch sizes its effectiveness depends on keeping proposal and state overhead low as concurrency and context grow. Online RLVR adds a distinct challenge: as the target policy changes during training, a drafter calibrated once can become progressively stale. We introduce DStreamer, a lossless speculative decoding framework with a single-pass diffusion-based in-model adapter that reuses the target model's cached KV state and requires no separate draft KV cache. DStreamer warm-starts the adapter with consistency distillation, then optimizes proposal paths with an acceptance-aligned reinforcement-learning objective under autoregressive verification, directly targeting the prefix-sensitive criterion that determines speculative utility. We evaluate DStreamer in the throughput-oriented regimes where speculative decoding is most constrained by proposal and state overhead: continuous-batched serving, long-form generation, and synchronous online RLVR. Across Qwen and GPT-OSS models, DStreamer expands the serving frontier under concurrencies 64-1024, outperforming DFlash and EAGLE-3 throughout the evaluated range and reaching up to 3.8x higher aggregate throughput than autoregressive decoding at matched per-request rate, while requiring no separate draft KV cache. DStreamer++ extends acceptance-oriented training to evolving policies while preserving exact on-policy rollouts, achieving 1.93-2.15x end-to-end RLVR speedup across Qwen3-4B, 8B, and 14B under synchronous 8xH100 training, while preserving final policy quality.

---


### 45. [Did It Actually Happen? Benchmarking Hallucinations in Instruction-Guided Procedural Video Understanding](https://arxiv.org/abs/2612.04816)

**<font color=#1a73e8>作者：</font>** Zhihang Chen, Di Wen, Wenhao Guo 等 16 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multimodal large language models (MLLMs) are increasingly used to understand procedural activities from egocentric videos, often with the help of textual instructions. However, textual instructions may differ from what actually happens in the video, leading models to make claims that are not supported by visual evidence. Moreover, a correct final answer does not necessarily mean that the model has correctly understood the underlying actions. In this paper, we introduce EgoProof, a benchmark designed to investigate these failures in procedural video understanding. EgoProof contains 5,010 multiple-choice and 242 temporal-localization questions from three existing datasets: IMPACT, EgoOops, and HoloAssist. We evaluate models under four textual instruction conditions to measure how their predictions change when the accompanying instructions are neutral, helpful, or misleading. We further introduce Dependency-Complete Accuracy (DCA), which evaluates whether a model correctly answers not only a procedural question but also the underlying visual questions needed to support its answer. Our evaluation of 17 MLLMs reveals substantial weaknesses. Misleading instructions increase the selection of a designated incorrect answer by 42.9-81.3 percentage points (pp) compared to neutral instructions on questions initially answered correctly without instructions. Furthermore, seven hallucination mitigation configurations achieve at most 7.8% DCA under misleading instructions, showing that reducing susceptibility to misleading text does not necessarily improve the understanding of visual evidence. EgoProof provides a benchmark for evaluating both the reliability of procedural judgments and their consistency with the observed video evidence. Data, code, and evaluation tools are available at this https URL.

---


### 46. [Hybrid-Recast: Converting Qwen3 to a GQA-Mamba2 Hybrid](https://arxiv.org/abs/2612.04818)

**<font color=#1a73e8>作者：</font>** Chaoquan Lin, Peixiang Tan, Yihua Yu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Hybrid-Recast converts a pretrained Transformer into a hybrid attention and state-space model. Starting from Qwen3-8B, we replace grouped-query attention (GQA) with Mamba2 in 17 of its 36 decoder layers and retain GQA in the other 19. We transfer pretrained weights and train the resulting Qwen3-Hybrid-Mamba2-8B model in four stages to recover performance after conversion.
The four stages use approximately 15 billion tokens in total, equivalent to 0.042% of the 36 trillion pretraining tokens reported for Qwen3. The hybrid model scores 93.48 on GSM8K and 90.70 on MMLU-Redux under our evaluation protocol, retaining 97.5% and 97.7% of the corresponding Qwen3-8B scores.
Including the fixed Mamba2 states, the hybrid model requires 35.0% less cache memory per request at 1,024 cached tokens and 45.7% less at 8,192, calculated from BF16 tensor sizes. We also reduce communication during distillation by transferring teacher hidden states and applying the teacher's output projection on the student side. At the same global batch size and sequence length, this change reduces the measured time per distillation step from 394.8 s to 9.3 s.

---


### 47. [MARPA: A Multi-Agent Large Language Model Framework Grounding Personalised Physical Activity Recommendations in Temporal Wearable Data](https://arxiv.org/abs/2612.04820)

**<font color=#1a73e8>作者：</font>** Xiaotong Yu, Joshua Y. Kim, HaeJin Lee 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Wearable devices provide rich temporal data on Physical Activity (PA), yet translating this into actionable recommendations of healthier behaviours remains a challenging problem. Most existing approaches rely on aggregated metrics (e.g. daily step counts) that fail to identify opportunity windows within a user's daily routine. Furthermore, current approaches rarely integrate dietary intake, user context and practical constraints into the analysis. We present MARPA, a multi-agent Large Language Model (LLM) framework that combines temporal PA analysis, dietary intake and user context to generate personalised PA reports containing both descriptive analyses and actionable recommendations. By employing specialised agents, including an eXplainable AI (XAI)-driven temporal agent to interpret time-series patterns, MARPA transforms high-dimensional wearable and lifestyle data into recommendations grounded in the user's specific context. We evaluated MARPA with 20 PA experts across five agent configurations. Our results show that adding temporal PA analysis increased report quality by 11.3% over an aggregated metric baseline (Holm-adjusted p = .047), while the full multi-agent integration of temporal, dietary and context agents increased quality by 34.7% (Holm-adjusted p $<$ .001). These findings demonstrate the potential of multi-agent LLM frameworks to convert temporal data on PA, diet and user context into personalised recommendations for healthier PA behaviours.

---


### 48. [Causal Claim-to-Trust Graph: Calibrating Long-Horizon Trust from Claim-Level Failure Provenance](https://arxiv.org/abs/2612.04824)

**<font color=#1a73e8>作者：</font>** Anand Ramaswamy Jayshree, Ritvij Sharma, Ekansh Agrawal 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Long-running LLM agent systems reuse the same specialized subagents again and again, so a supervisor's trust in each of them is state that carries forward. Yet when a recommendation is rejected, the supervisor usually learns only that the agent was wrong. The same wrong answer can come from missing context, a failed tool, a task routed to the wrong specialist, or a genuine reasoning weakness, and each cause implies a different future. We propose a Causal Claim-to-Trust Graph that extends claim-level provenance with failure cause, persistence, scope and resolution state, and we build CausalTrustBench, a matched counterfactual benchmark (200 base tasks, 800 episodes) in which the subagent, task, wrong recommendation and rejection are held fixed and only the cause changes. Across three model families and one heterogeneous team, supervisors with outcome-only memory over-penalize resolved transient failures and under-react to persistent weakness. Cause-aware graph state lowers delegation regret and false-claim survival, and a scoped update rule driven by the true cause removes most of the calibration error (trust-calibration error 0.068 to 0.024). But the graph by itself does not consistently beat a skill-conditioned baseline, and a rule driven by LLM-inferred causes recovers only part of the gain, mainly because supervisors rarely recognize missing context. Downstream task success barely moves, so the benefit lies in oversight decisions rather than accuracy.

---


### 49. [OverReach: Permitted MCP Tool Calls That Reach Beyond the Grant](https://arxiv.org/abs/2612.04826)

**<font color=#1a73e8>作者：</font>** Nguyen Tran Thanh Lam  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> AI agents reach issue trackers and other multi-user systems through Model Context Protocol (MCP) servers, and operators restrict them with gateways that check each tool call, by its name and arguments, against a least-privilege policy. The backend, however, resolves related objects: a permitted read of one issue can return the issue that blocks it, and a permitted comment can append a cross-reference to another issue. We call such a permitted call an over-reach. We present OverReach, a method for measuring what a permitted call returns or changes: policy authors do not see the test cases, benign and violating calls are compared at the policy decision point, and a database oracle decides the outcome. Behind ToolHive and agentgateway, blind policies permitted over-reach on four backends: two issue trackers, a wiki and a calendar. On Gitea, reads delivered another user's private issue in 10 of 10 repetitions per gateway, and the benign and the violating call were identical on every attribute the policies read. Our response filter missed locators in generated text, which agentgateway's native guardrails, with our rules, caught; neither response-side control stopped the writes. The user's own unscoped credential removed cross-user cases but not those reaching the user's other objects. A GitLab project token stopped every measured cross-project disclosure and write, leaving only a count, but its unit is the project. A filter that deleted foreign records made two LLM agents deny existing dependencies; behind a placeholder, this was not observed.

---


### 50. [LongMemOS: Zero-LLM-Write Deterministic Long-Term Memory for Enterprise AI Agents](https://arxiv.org/abs/2612.04831)

**<font color=#1a73e8>作者：</font>** Yi Wang  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Long-horizon enterprise AI agents must preserve evolving facts, implicit preferences, and policy revisions across extended multi-session histories. Existing agent memory pipelines often invoke LLMs and dense embeddings at write time to extract facts or rewrite summaries, adding per-turn inference costs, endpoint coupling, and provenance loss.
We present LongMemOS, a single-executable Rust deterministic memory operating system with a zero-LLM, zero-learned-embedding write path. Incoming turns are persisted offline in an encrypted, append-only local store split at 32 KiB UTF-8 boundaries, with server-assigned monotonic sequence numbers, SHA-256 verification, and an embedded lightweight graph index. Conflict tracking and multi-path retrieval are decoupled from writes via explicit supersedes chains and optional asynchronous consolidation.
Using one frozen binary (SHA-256: 6fe5dc92...), we evaluate five public benchmarks across six sets (10,957 evaluations): 95.40% on LongMemEval-S (477/500), 92.40% on LongMemEval-M (462/500), 92.86% on LoCoMo Cat 1-4 (Cat 5: 65.02%), 71.22% pass on BEAM 1M/10M subsets (641/900; mean 65.24%), 75.92% mean (80.36% pass, 65.42% >= 0.9) on PersonaMem-v2 128k (5,000 items), and 75.92% micro-avg (66.96% four-cap pooled; 64.75% paper-grouped R@10; 63.64% R@5; 91.00% CR-SH; 10.00% CR-MH) on MemoryAgentBench (2,071 items). Frozen 6fe5dc92 reports 167 ms cold start, ~75 MB typical RSS, and ~195 MB peak on BEAM-10M (USD 0 write-time model fee); separate v2.1 tests measure 40.3 ms (Linux/WSL2) and 59.3 ms (Windows) cold starts. We release the 10,957-record sanitized audit kit, offline verifier, UAMP v0.2.0 spec, and failure diagnostics.

---


> [!TIP]
> 当前位于：**1-50**（第 1/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：**1-50** | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-274](./part-06.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
