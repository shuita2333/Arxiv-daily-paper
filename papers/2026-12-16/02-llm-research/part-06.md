# 🧠 大模型相关研究 | 2026年12月16日

> 本类共 **486** 篇论文：已确认 **455** 篇，待复核 **31** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**251-300**（第 6/10 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | **251-300** | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-486](./part-10.md)

---

### 251. [El Agente Creativo: The Many Ways an Idea Begins](https://arxiv.org/abs/2612.21016)

**<font color=#1a73e8>作者：</font>** Zijian Zhang, Jérôme F. Gonthier, Kouhei Nakaji 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> An autonomous research agent should not only automate established workflows: it should also propose research ideas on its own. When one agent handles both ideation and implementation, should it write the ideas itself or direct separate calls to write them? We introduce El Agente Creativo to study this division of work. In El Agente Creativo, a coding agent runs ideation as a campaign: it commissions each idea from a separate Writer call that starts with fresh context, and it adapts directions and literature searches to population-level feedback. The controller cannot author or edit ideas, rank the final portfolio, or invoke selection; an external selector chooses the finalists. To assess idea quality, we ask language-model judges to choose between two finalists, one from each method. We report the preference rate minus 50% in percentage points (pp). When each method produces the same number of ideas, independent writing was preferred to writing and self-selection by a single coding agent (+33.3 to +43.2pp across model families). El Agente Creativo was preferred to a baseline that simply generates four times as many raw ideas (120 vs. 30) (+23.2pp), and to a fixed pipeline that commits its directions before generation (+16.0pp). Our findings suggest that autonomous research agents should delegate the development of individual ideas to independent writers and use feedback on the growing pool to decide what to explore next.

---


### 252. [Lost Between Agents: How Do Task Instructions Drift Across LLM Agents?](https://arxiv.org/abs/2612.21020)

**<font color=#1a73e8>作者：</font>** Zhuoying Ou, Lejun Zhang, Tong Wan 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> Multi-agent LLM systems solve complex tasks through communication, and successful collaboration depends on whether important task information is preserved as messages pass between agents. Existing evaluations mainly measure final task performance or overall message similarity, but they do not show what changed during communication or whether those changes actually mattered. This gap raises a key question: how can we identify information loss in agent communication and determine which changes affect downstream behavior? Importantly, a change that occurs frequently is not necessarily the one that matters most to the receiving agent. To address this question, we study sequential task specification handoffs and introduce CommAudit, a protocol for auditing how specifications change as they pass between agents. CommAudit measures both how often task constraints change, which we call exposure, and how much those changes affect the executor, which we call impact, using matched repair and control interventions. Using this protocol, we find that repairing the changes identified by CommAudit consistently improves executor accuracy over stylistic controls across communication agents powered by four different LLMs. Moreover, across three benchmarks and four communication agents, the most frequent change type differs from the one with the largest downstream effect in six of twelve settings, while the same change counts can still lead to different repair outcomes.

---


### 253. [State Tracking and Decision Reliability in Small Language Models: Evidence from Multi-Turn Graph Tasks](https://arxiv.org/abs/2612.21021)

**<font color=#1a73e8>作者：</font>** Apurbo Banik Turjo, Sushmita Paul, Chowdhury Mohammad Rakin Haider  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Small language models (SLMs) can choose a valid next action yet lose track of the work that remains. We study whether task state is better maintained across turns by the environment, through reminders written as prose or as structured fields, or by the model itself, through memory it writes. We also vary which earlier dialogue and reminders the model can still see. Across 96,000 multi-turn breadth-first search (BFS) and depth-first search (DFS) episodes with four SLMs, what the reminder contains matters more than its format. For example, supplying the BFS queue raises completion from 24.5% to 87.8%, and supplying the DFS stack raises it from 46.9% to 79.2%. Once the queue or stack is supplied, earlier reminders help three models backtrack in DFS, but lead the fourth to stop reasoning and abandon the BFS queue. Model-written memory is almost always well-formed, yet DFS correctness falls from 60.9% to 18.7% when that memory must replace the dialogue. Traces, rated by an LLM judge and checked against the logs, show three recurring failures: pending work dropped during an accepted update, moves saved as done before they are confirmed, and rejected actions repeated after feedback. Evaluating state tracking therefore means checking the record a model carries to its next turn as well as the action it takes.

---


### 254. [One Set, Every Step: Horizon-Resolved Token Pruning for Vision-Language-Action Models](https://arxiv.org/abs/2612.21026)

**<font color=#1a73e8>作者：</font>** Jing Li, Hongyu Qu, Rongxing Ding 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Action-chunk vision-language-action (VLA) models predict multiple future actions per inference, yet dense visual tokens remain costly during closed-loop control. Existing pruning methods typically select a shared token set based on global or aggregate relevance, overlooking individual future steps. Our analysis shows that visual relevance is highly similar across nearby steps but becomes less similar as the step gap grows, while global rankings miss some step-specific high-relevance tokens. To address this gap, we introduce HorizonPrune, a training-free, horizon-resolved visual token pruning framework combining future-step coverage selection with visual evidence maintenance. Specifically, Future-Action Coverage Selection (FAC) retains a globally important core and greedily selects complementary tokens to reduce step-wise coverage deficits under a fixed budget. To support this selection, Risk-Guided Candidate Refresh (RGCR) mitigates premature candidate loss through risk-triggered dense keyframe propagation while enabling earlier pruning during stable low-risk periods. Cross-Frame Evidence Revalidation (CFER) further matches historical compensation evidence to current-frame tokens, temporarily protecting matched candidates for FAC revalidation. On LIBERO, HorizonPrune incurs 5.44ms of pruning overhead while reducing LLM-and-control latency by 40.90ms. Across LIBERO and SimplerEnv, HorizonPrune improves average success rates with 1.47x and 1.45x inference speedups, respectively, while reducing Transformer-backbone FLOPs to 30% of the unpruned models. Real-world evaluation further shows a 1.62x policy inference speedup with comparable task success.

---


### 255. [Automating Combinatorial Optimization Knowledge Transfer with LLMs](https://arxiv.org/abs/2612.21047)

**<font color=#1a73e8>作者：</font>** Ni Zhang, Yining Ma, Han Zheng 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Developing combinatorial optimization algorithms is time-consuming and labor-intensive. While recent LLM-based methods enable automated algorithm design, they often overlook the transferable knowledge encoded in mature solvers. In this paper, we study Automated Knowledge Transfer (AutoKT), which asks: to what extent can LLMs automate knowledge transfer from a source solver to a target problem? To this end, we formalize the algorithmic knowledge space and transfer process, defining a comprehensive evaluation protocol across three tiers: same-domain, cross-domain, and new-domain transfer. We then develop a three-stage agentic framework: a local migration stage that incrementally constructs a scaffold from localized source knowledge, a global migration stage that coordinates the transferred knowledge, and a validation stage to ensure correctness. Extensive experiments demonstrate AutoKT's effectiveness across all three tiers, outperforming both strong domain heuristics and general-purpose coding agents. We further provide in-depth analyses revealing key insights into AutoKT's behavioral patterns and knowledge transferability, offering useful takeaways for the community.

---


### 256. [LESBench: Can Language Models Reliably Update Evidence Certainty in Living Evidence Synthesis?](https://arxiv.org/abs/2612.21062)

**<font color=#1a73e8>作者：</font>** Joytun Tonny, Sajidur Rahman, Md. Faiyaz Abdullah Sayeedi 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Living systematic reviews are updated as new trials appear. At each update, reviewers decide for every outcome whether its GRADE certainty rating (a judgment of how much confidence the evidence supports) should change, and why. This step is done by hand, and existing benchmarks do not test it. We introduce LESBench (Living Evidence Synthesis Benchmark), built from the full version histories of ten Cochrane reviews and checked against the official PDFs. It contains 176 version-to-version outcome transitions and 1,409 questions in five task categories, from rating lookup to change explanation and abstention. Ratings rarely move (27% of transitions), and when they do, they do not follow the volume of evidence: 18 of the 22 downgrades happen while the number of studies grows. We evaluate four LLMs, three runs each, in four settings that differ only in the context given before each question, on the 967 questions all four settings share. Given the published rating, models answer 99.9% of questions correctly. Given the prior rating and the new trial reports (the real update task), they reach 52.0%, below simply copying the prior rating (59.0%), and they often abstain where a rating can be derived. A fourth setting adds the updated pooled estimate and a rating derived from it by GRADE rules, with a three-model vote where the rules cannot decide. Accuracy rises to 60.8%, what that rating alone scores (60.0%): the models answer correctly 97.4% of the time when it is right and 2.6% when it is wrong. Updating certainty from new evidence remains an open problem.

---


### 257. [Diagnosing and Mitigating Context-Induced Failures in Personal Object Recognition with Vision-Language Models](https://arxiv.org/abs/2612.21065)

**<font color=#1a73e8>作者：</font>** Parsa Razmara, Seyedarmin Azizi, Sajjad Ghiasvand 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A user shows a visual assistant a photo of their object, says where they left it, and asks whether it is in a new photo. The remark is true but out of date, and it does not show which object in the new photo is theirs. People ignore it: in our study they still said "yes" to the moved object. Many vision-language models (VLMs) do not. We keep the photos fixed. The remark then makes the model worse at telling the user's moved object from a lookalike in the old spot in 59 of 64 pairs of 16 open VLMs and four datasets, including photos from real homes. Four of six closed models also say "yes" to the moved object less often. The cost remains when the remark comes from an earlier turn or a simulated memory, and unrelated remarks can hurt too, though usually less. Yet when asked whether the new photo shows the same object as the user's photo, seven models lose almost nothing. The failure depends on how the question is asked. We build two fixes on this. LoCo (Locate-then-Compare) has a localizer find the candidate and then a verifier, which we train on object pairs from videos, compare crops of the two objects. This removes nearly all of the cost on four datasets. PaST (Place-free STeering) is a lightweight fix inside the model, whose weights stay frozen. Activation patching traces much of the effect to a few attention heads, and PaST adds learned vectors to the middle layers. It is trained without any message that mentions a place and needs no second model call. Both fixes cut the cost to under half a point.

---


### 258. [Predicting the Multidimensional Impact of Generative AI in Education: Integrating Computational, Educational and Viability Benchmarks](https://arxiv.org/abs/2612.21076)

**<font color=#1a73e8>作者：</font>** Natalia I. Kucirkova, Sherlyn Samuel, Aanchal Kapur  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> While educational evaluation has a longstanding scientific tradition, the integration of generative artificial intelligence (GenAI) into educational technology (EdTech) introduces new measurement uncertainties concerning the relationships between computational capabilities, pedagogical behaviour and educational outcomes. An integrated measurement architecture is needed to examine whether and under what conditions superior computational performance translates into greater educational impact. Drawing on previous work that specified five dimensions of educational impact (efficacy, effectiveness, ethics, equity and environment) and viability benchmarks for implementation, we propose a predictive evidence architecture that integrates educational AI benchmarks with conceptual alignment with the Science of Learning. Within this architecture, we articulate a simulation protocol that specifies the hypothesised relationships between distinct levels of measurement, establishes weight-of-evidence criteria for determining their respective evidential strength and specifies how these relationships can be operationalised and empirically calibrated within synthetic testbed simulations. Situated within the emerging science of simulation-based evaluation, this approach extends evaluation beyond retrospective assessments towards prospective and conditional predictions of educational impact.

---


### 259. [Onus: Guilty Until Proven Better - Self-Improving Tool-Using Agents Without Verifiers](https://arxiv.org/abs/2612.21080)

**<font color=#1a73e8>作者：</font>** Yousef A. Radwan, Ahmad Yehia, Aly O. Abdelkareem 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Tool-using LLM agents now do open-ended expert work that no trusted verifier can score, and teams using frontier models through an API cannot change the weights; they can change only the agent's package: its prompts, skills, tool grants, approval gates and code. Most self-improving agents keep a package change that scores best on a benchmark or that an LLM judge prefers, so they can keep changes that only look better: a lucky run, or an answer the judge happens to like. We propose Onus, a training-free method that treats every change as guilty until proven better. LLM judges from different vendors read the agent's runs and propose changes from failures that at least two of them agree on, but their findings never decide what is kept: a change stays only if its test flips from fail to pass and a pre-registered paired evaluation shows a statistically supported gain on the cases it targets while negative controls still pass. We study Onus on 126 paired evaluations of changes to the agents of an industrial chip-design platform, run while the method was being developed. On their recorded runs, keeping the best-scoring candidate accepts pure noise in 30% of single-candidate comparisons (58% for the best of eight); Onus accepts it in 0.07% (0.81%). Re-analysed under Onus's rule, the layout changes show a statistically supported gain of +34 points on the cases they target, and no suite shows a supported loss on controls. The rule confirms 1 of the 12 reported gains with raw data: 9 of them rest on fewer than six differing pairs, too few for an exact paired test at any effect size, which gives a concrete design rule for agent evaluations. We make no held-out claim.

---


### 260. [Whadro: Weather-Uncertainty-Aware, Hotel-Anchored Dynamic Route Optimization for One-Day Tourist Itineraries](https://arxiv.org/abs/2612.21082)

**<font color=#1a73e8>作者：</font>** Santanam Wishal, Charlene Silver  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> We study one-day itinerary planning as a time-dependent orienteering problem with time windows that starts and ends at the traveler's hotel, includes an optional mid-day hotel break that resets fatigue, and takes weather uncertainty from ensemble forecast scenarios. Attraction scores are discounted by a weather-sensitivity factor and aggregated as a convex mix of expected value and lower-tail CVaR. We solve the problem with an adaptive large neighborhood search (ALNS) that includes a joint "attraction plus break" insertion move, and we add event-triggered replanning with a plan-stability penalty. We expose the planner to LLM agents through a typed tool layer and an MCP server. On 180 synthetic instances (15-60 candidate attractions, three weather regimes) WHADRO improves the objective by 20.7% over an identical ALNS that ignores weather, by 28.6% over the same planner without the hotel break, and by 12.3% over a genetic algorithm at n=60, with paired Wilcoxon p < 0.001. Against an exact solver on 6-10 attractions, ALNS is within 0.37% of the optimum on average (optimal on 130 of 150 instances). We also report negative findings: the weather-aware search operators and the CVaR term give no significant benefit over a mean-weather variant in our setting, and adaptive replanning reduces lateness (5.6 to 0.7 minutes) but not realized utility. All experiments use synthetic data; code and results are released for reproduction.

---


### 261. [A Sequence Modelling Approach for Efficient Uncertainty Quantification for Large Language Models](https://arxiv.org/abs/2612.21091)

**<font color=#1a73e8>作者：</font>** Hoang Bao Nguyen  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Measuring the certainty of a large language model within practical deployment constraints remains an unsolved problem. LLMs are trusted in critical environments, such as question answering or agentic workflows in healthcare, education, law, and business, however lack a way to accurately measure how confident a model is in its answer, resulting in model answers that lack transparency into their faithfulness when we need to know when responses are to be trusted or not. In this work, we propose a time-series based uncertainty quantification method, TPSeq-UQ. Specifically, we treat tokens as time-steps and token level probabilities as timestep feature vectors, using only information that is practically available in commonly used inference services. We show our method reaches the performance of common uncertainty frameworks such as semantic entropy, while expending orders of magnitude less compute, and negligible added latency. Our findings show that quantifying certainty is feasible from a sequence modelling standpoint. More broadly, we present a method that is capable of accurate uncertainty scoring that is practically deployable as a guardrail in real world inference environments at scale.

---


### 262. [Task Flags or Geometry? Disentangling Input Conditioning, Dimensionality Budgets and Field Provenance in Text Embeddings](https://arxiv.org/abs/2612.21118)

**<font color=#1a73e8>作者：</font>** Mounika Kamsali Veera, Aditya Mulik  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Text embedding pipelines rarely pass raw input to an encoder; instead, they add API task flags, inline instructions, truncation, and prepended document titles, mixing model quality with wrapper choices. We separate these factors across two Gemini API encoders (Gemini-001 and Gemini-2), two open encoders (BGE-small and E5-small), and TF-IDF on SciFact, STS-B, Banking77, and 20 Newsgroups. Our API probe shows consecutive releases change behavior without warning: Gemini-001 responds to taskType and title, whereas Gemini-2 accepts both parameters while returning unchanged vectors. Conditioning helps only through each model's trained interface, and linear probes absorb global shifts that hurt unsupervised retrieval and clustering by compressing vector geometry and narrowing cosine margins. When aligned cues conflict with inline instructions, the text overrides the flag and lowers SciFact nDCG@10 by 3.5-9.8 points on every encoder. Under Matryoshka slicing, 768-d vectors preserve quality; 128-d vectors with aligned flags keep coarse tasks near bare 3072-d levels, yet body-anchored retrieval drops sharply. Prepending titles inline helps claims that share title words but hurts body-anchored claims unless an honored API title field is used.

---


### 263. [Integrating Agentic AI and Spatial Computing for Adaptive Neurodevelopmental VR Therapy](https://arxiv.org/abs/2612.21143)

**<font color=#1a73e8>作者：</font>** Francisco Javier Postigo-Capellan, Jose Manuel Alcalde-Llergo, Araceli Sanchez-Raya 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Virtual Reality (VR) provides a highly controlled, secure environment for training Activities of Daily Living (ADLs) in children diagnosed with neurodevelopmental disorders. Traditional clinical interventions often struggle with the generalization gap, where skills acquired in a sterile clinical setting fail to transfer to the real world due to a lack of embodied engagement, contextual similarity, and spatial depth. Current standalone VR solutions face a severe software engineering limitation: reliance on rigid, deterministic state machines. These static architectures lack dynamic adaptability, frequently causing cognitive blocks when users deviate from expected paths. This paper presents the design of a modular VR platform that implements evidence-based clinical practices to guide pediatric patients through therapeutic minigames. To overcome deterministic limitations, we embed an Agentic AI assistant. By utilizing a network of exocentric virtual cameras, the system bypasses standard LLM spatial hallucinations; it analyzes real-time frames during user blocks to deliver accurate, context-aware spatial guidance via 3D audio. This architecture bridges embodied therapeutic mechanics with agentic perception, providing a failure-tolerant tool designed to maximize patient autonomy, reduce anxiety, and ensure continuous therapeutic adherence.

---


### 264. [Can we make AI laugh? Comparing funniness ratings given by humans and machines](https://arxiv.org/abs/2612.21158)

**<font color=#1a73e8>作者：</font>** Joe Toplyn, Ori Amir  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> A conversational AI system is perceived as more humanlike when it exhibits a sense of humour. To achieve this, the system must not only generate humorous utterances but also recognise them and assess how funny a typical human would find them, enabling appropriate reactions to them. While prior work has advanced binary humour detection, little progress has been made in developing robust automated systems to measure the degree of funniness. To address this research gap, this paper compares methods for measuring how funny short texts are likely to be perceived by typical American adults. Those methods include numerical ratings by crowdsourced human evaluators, by naive and humour-theory-specific large language models, and by a hybrid AI system introduced in this paper, Witrater, which achieved the strongest overall agreement with the JEST funniness benchmark, ranking first on quadratic weighted $\kappa$ and among the top AI systems on Spearman's $\rho$. Additionally, our findings suggest that AI systems could assess the perceived funniness of short texts more effectively than crowdsourced human evaluators in some contexts, potentially advancing the development of conversational systems that can mimic a sense of humour so as to enhance human-computer interaction.

---


### 265. [Practical Implications of Softmax and Cross-Entropy Numerical Issues](https://arxiv.org/abs/2612.21198)

**<font color=#1a73e8>作者：</font>** Chang Sun, Haiyang Wang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Barron et al.~\cite{barron2026fix} identify two floating-point defects in common (log) softmax and cross-entropy implementations, in which hard-target gradients round to zero above a precision-dependent logit-margin cliff, and separate evaluation of student and teacher softmax probabilities cancels when their logits nearly coincide. Across controlled diagnostics and language-model validations up to 8B parameters, we find that output-loss fixes improve training outcomes if, and likely only if, four conditions hold simultaneously: (C1) shifted log-sum-exp normalizers round to unity within half a ULP of the reduction accumulator, or student and teacher logits coincide within one ULP. (C2) no mechanism contributes order-of-one gradients mask ULP-level loss residuals presents, such as the existence of unmemorized examples, dropout, or label smoothing. (C3) adaptive optimizers amplify those residuals along flat or training-Fisher-nullspace directions unconstrained by weight decay. (C4) targets follow a deterministic, noise-free rule shared by training and test inputs, where infinite margins are optimal. Conditions (C1)-(C3) determine whether optimization trajectories change beyond hardware nondeterminism, and (C4) determines whether the resulting change is beneficial. As practical pretraining, finetuning, distillation, and preference-optimization pipelines violate (C1)-(C3), optimizer updates and held-out metrics usually change only within hardware nondeterminism. On the other hand, extending backward zero-sum conservation from the output loss to streamed tiled attention kernels removes systematic query and key gradient bias, a potentially useful kernel application for the proposed softmax fixes.

---


### 266. [Covert Attenuation and Trainable Persistence of Antagonistic Behavior in LLMs](https://arxiv.org/abs/2612.21216)

**<font color=#1a73e8>作者：</font>** Tomer Karmazin, Rebecca Ramnauth, Guy Laban  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> A large language model (LLM) can comply with a behavioral instruction in form while substantially altering its substance. We identify covert behavioral attenuation, a phenomenon in which models systematically soften requested social behaviors without explicitly refusing, rendering this deviation invisible to refusal-based evaluations. We introduce RAGE, a framework grounded in social psychology for specifying, eliciting, and evaluating antagonistic behavior across six behavioral categories, three intensity levels, and six interactional tactics. Across 18 LLMs, four models from two providers exhibited covert attenuation of antagonistic behavior despite a 0% refusal rate, a pattern independently confirmed by human raters. Attenuation was selective, with models softening overt aggression while faithfully reproducing manipulative behaviors such as gaslighting and condescension. Across 40,320 conversational responses, 10 of 12 models reverted toward cooperative behavior once persona instructions were withdrawn. While activation steering failed to sustain antagonism across turns, fine-tuning on conversations from models that maintained their personas established persistence across four model families, at the cost of increased over-refusal on benign requests in both models tested for this effect. Our findings establish behavioral fidelity and conversational persistence as distinct, measurable dimensions of LLM controllability that conventional refusal metrics overlook.

---


### 267. [Does Better Rationale Generation Improve Classification? Context-Aware Fusion and Dual-Head Reasoning Distillation for Small Language Models](https://arxiv.org/abs/2612.21229)

**<font color=#1a73e8>作者：</font>** Guibin Chen  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Small language models (SLMs) offer an attractive balance between semantic understanding and inference cost for large-scale classification. However, numerical evidence extracted from contextual data is awkward to represent as text, and better generative reasoning does not necessarily imply better discriminative decisions. We investigate these challenges in query--product relevance classification with a context-aware dual-head framework. A lightweight multilayer perceptron integrates numerical statistics of the candidate set with a final-layer language-model representation, avoiding textual serialization of numerical features. A discriminative head predicts relevance, while the original language-model head provides structured teacher-rationale supervision during training. We further examine rejection sampling and group relative policy optimization (GRPO) for factor-level rationale optimization. Preliminary results on a query-disjoint binary adaptation of the public ESCI dataset suggest that numerical fusion improves ROC-AUC from approximately 0.69 to 0.70, with a further gain of approximately 35 basis points from joint rationale supervision. Subsequent GRPO increases agreement with teacher factors by approximately 100 basis points, while classification ROC-AUC and macro-F1 exhibit no discernible improvement in the preliminary comparison. These observations motivate evaluating generative supervision in terms of downstream decision utility rather than rationale agreement alone. The framework retains direct discriminative inference without autoregressive rationale decoding.

---


### 268. [PreMortem: Predicting the Payoff of Agentic Code Changes](https://arxiv.org/abs/2612.21234)

**<font color=#1a73e8>作者：</font>** Shrey Pandit, Yang Li, Yiran Zhao 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Autonomous coding and research agents improve programs through iterative experimentation, yet most proposed changes fail to improve the target metric. We investigate whether LLM judges can predict the outcomes of these changes before costly execution. We introduce PREMORTEM, comprising 448 changes proposed, planned, implemented, and evaluated by state-of-the-art agents across 62 tasks in performance engineering, machine learning, and GPU kernel optimization. We evaluate twelve LLM judges under pointwise, pairwise, and listwise protocols, with access to improvement ideas, implementation plans, or code diffs. Given plans, eleven judges perform above chance in pointwise prediction (within-task AUROC: 0.602-0.728). The two strongest outperform the agent's in-loop reviewer (0.609), which sees only ideas, but neither surpasses it when given the same information. Pairwise prediction proves harder: distinguishing gains from regressions yields accuracies of 0.608-0.649 with plans and up to 0.753 with diffs. Including near-ties further reduces accuracy to 0.514-0.575 with plans and at most 0.671 with diffs. We also uncover a systematic bias toward later changes: all twelve judges favor changes building on earlier accepted improvements, even when the earlier changes are better. Providing measured task history mitigates this bias for the three judges tested. Increased reasoning effort, web search, and unweighted judge ensembles yield no statistically significant improvements. Finally, using recorded execution times, we find that ranking five candidate plans or diffs fails to reduce time per successful improvement, while pointwise filtering helps only when replacement ideas are sufficiently cheap to generate. Together, these findings reveal both the promise and limitations of LLM judges for improving the efficiency of autonomous experimentation

---


### 269. [InnovatorVL-v2: A Multimodal Large Language Model for Scientific Discovery and Industry](https://arxiv.org/abs/2612.21257)

**<font color=#1a73e8>作者：</font>** Tianle Niu, Junjie Chen, Yuhang Han 等 16 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We introduce InnovatorVL-v2, a dense 9B-parameter multimodal model built on Qwen3.5-9B-Base that strengthens both general and scientific understanding through a training pipeline centred on systematic curation of public multimodal corpora. The training pipeline combines data selection, instruction synthesis, mixture optimisation, and token-level credit assignment. Recursive self-improvement guides data scoring and retention-range search for continued pre-training. For supervised fine-tuning, failure-guided synthesis creates evidence-grounded instructions for problem types identified from development-set errors. Accepted synthetic examples are combined with original instructions before joint selection using the same curation procedure. Rank-based mixture optimisation then adapts MergeMix's model-merging proxy to select proportions for the retained data using within-benchmark ranks. For reinforcement learning, we introduce Visual Evidence-Calibrated Reinforcement Learning (VEC-RL), which applies Outcome-Conditioned Visual Credit (OVC) to redistribute sequence-level advantages across tokens. Across 22 benchmarks, InnovatorVL-v2 achieves average scores of 80.18, 59.71, and 61.56 in general, scientific, and spatial understanding, respectively, leading all compared baselines in every category. Relative to Qwen3.5-9B, InnovatorVL-v2 improves general and scientific averages by 3.32 and 17.70 points, respectively, and outperforms it on 21 of the 22 benchmarks.

---


### 270. [KernelFuser: Automating Kernel Fusion with LLM Agents](https://arxiv.org/abs/2612.21258)

**<font color=#1a73e8>作者：</font>** Wenbin Wang, Junqing Zhou, Ethan Che 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Kernel fusion merges memory-bound operators into neighboring GEMM and attention kernels so that intermediate tensors stay on chip. These fused kernels are still written by hand for each model and GPU. LLM agents can now write GPU kernels, but handing fusion to them raises two risks. A kernel with correct outputs can still change the parameter updates in training, and a correct kernel can lose to the fastest unfused implementation. We present KernelFuser, which plans fusions on the forward and backward graphs of a PyTorch module and lets LLM agents write the fused kernels. Fixed gates admit a kernel only where it preserves every parameter update and beats the fastest unfused implementation. Before any kernel is written, a cost model predicts whether a fusion pays off by comparing the time of the kernels that it removes with the time that it adds to the GEMM or attention kernel on other models. Several generated kernels raise the training throughput of an industrial ranking model on B200 GPUs by more than 10%. On open-weight LLMs, the gates admit the fused attention kernel in 142 of 216 H200 configurations and agent-written decode steps in 57 of 78 valid A800 configurations.

---


### 271. [Drift and Distance: When Is Score Centering Enough in Asynchronous RL?](https://arxiv.org/abs/2612.21267)

**<font color=#1a73e8>作者：</font>** Shu Liu, Qi Fang, Shubham Agarwal  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In asynchronous reinforcement learning (RL) for large language models, the trainer learns from data that an older policy sampled. Score centering (SC) removes drift, the most harmful error that this staleness causes. Prior work pairs SC with truncated importance sampling (TIS) and trains stably, while other work finds that the same combination can collapse. We find that both results are right, each in its own setting. What separates the settings is how far the trainer moves from the sampler before fresh data arrives. We call this distance and measure it with the KL between the two. A larger batch averages away the noise part of this distance, while the signal part is learning itself and piles up on stale data.
We vary staleness, batch size, and learning rate on Qwen3.5-0.8B-Base and Qwen3.5-4B-Base. Without SC, training collapses with or without importance sampling. With SC, training stays stable while the trainer stays close to the sampler, but it can still collapse with small batches and stale data. In these settings, TIS and masked importance sampling (MIS) keep the trainer somewhat closer, but do not prevent collapse. A KL penalty toward the sampler prevents collapse but requires tuning, and even a tuned penalty only comes close to matching a lower learning rate. A larger batch, a lower learning rate, or less staleness each rescue SC by shrinking a different part of the distance.

---


### 272. [Matryoshka Transcoders and Hierarchy Misalignment: When SAE Absorption Protection Does Not Transfer](https://arxiv.org/abs/2612.21282)

**<font color=#1a73e8>作者：</font>** Quoc Dat Ngo, Hung Nguyen  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Sparse autoencoders (SAEs) decompose activations into sparse, interpretable features and have become a central tool for mechanistic interpretability. Transcoders extend this approach to computation by mapping MLP inputs to MLP outputs, making them attractive for circuit-level analysis. We ask whether a prominent SAE reliability fix, Matryoshka nested-prefix training, transfers to transcoders. In SAEs, Matryoshka training reduces feature absorption by encouraging broad features to appear in early dictionary prefixes. Training Gemma-2-2B MLP transcoders at width 16k under a matched recipe, we find that Matryoshka models form genuine prefix hierarchies but do not inherit this advantage. Flat BatchTopK reconstructs the MLP output better, learns cleaner first-letter features, and has slightly lower full absorption. Our bridge controls recover the expected Matryoshka advantage once the cross-space map is removed, which shows that the failure is specific to predicting MLP outputs from MLP inputs. We identify the mechanism as hierarchy misalignment. Prefix losses reward covariance with the reconstruction target, so early transcoder groups prioritize directions that predict the MLP output rather than broad source-space semantic parents. When we add a source-space term to the loss, full absorption falls by a factor of 5 to 17 in both Matryoshka and BatchTopK transcoders at the tested layers where source and target letter geometry diverge, but Matryoshka does not regain a consistent advantage. Our results show that hierarchical sparse-dictionary objectives do not preserve interpretability properties by default. For dictionaries that map between activation spaces, the key question is not whether a hierarchy forms, but what geometry that hierarchy is trained to organize. Code is available at this https URL.

---


### 273. [KC-Kit: Refining Knowledge Components with Testable Natural-Language Rules](https://arxiv.org/abs/2612.21287)

**<font color=#1a73e8>作者：</font>** Alex Archebasov, Eason Chen, Ayush Sehgal 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Fitting knowledge-component (KC) models to learning records reveals where students struggle. Human expertise is required to understand how these KC models label tasks with KCs, how to fix them when they fit data poorly, and how insights from these fixes can improve instruction. We test whether large language models (LLMs) can help. We present KC-Kit, an LLM agent that improves these models and writes plain-language rules explaining which tasks require each skill. It tests proposed changes for fit to student responses and checks whether a separate evaluator can use the rules to reproduce the task labels. We call this test attribution quality, a measure of executable interpretability. Across two datasets, we ran three searches for each of three initial KC models. All nine models improved fit and six improved fit beyond an existing approach (Learning Factors Analysis). For learning analytics, generated KC rules demonstrate interpretability by largely replicating human labeling. An ambitious goal for KC-Kit is to replicate prior human expert discoveries that led to KC model improvements. We demonstrate progress toward this goal on an example from literature. These results support automated model refinement with explanations that can be tested and reviewed to inform instruction.

---


### 274. [Learning Robust Visual Grounding from Noisy Referring Expressions and Bounding Boxes](https://arxiv.org/abs/2612.21293)

**<font color=#1a73e8>作者：</font>** Haoran Zhu, Wen Yang, Chang Xu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Visual Grounding (VG) aims to localize objects referred to by natural-language expressions. In specialized domains such as autonomous driving and medical imaging, VG provides an efficient way to connect domain-specific descriptions to image regions, supporting expert interpretation and decision-making. However, limited domain knowledge in vision-language models (VLMs) and human annotators usually lead to inaccurate descriptions and bounding boxes (i.e., label noise) in VG training data. To systematically investigate this problem, we characterize label noise according to the visual and linguistic nature of grounding supervision, establishing a VG label noise benchmark across six specialized domains. Our analysis reveals that grounding models can still identify relevant object regions under noisy supervision, but misleading visual and linguistic information often leads to incorrect final predictions. Motivated by this observation, we propose Robust Grounding DINO (RG-DINO), which exploits reliable visual and localization priors to mitigate linguistic and localization noise. Specifically, we extract visual priors from regions with strong responses to rectify corrupted linguistic representations and introduce causal verification to encourage effective use of these priors. Furthermore, we leverage the model's localization predictions to guide multiple-instance learning for refining noisy bounding boxes. Extensive experiments demonstrate the effectiveness and robustness of RG-DINO across six domains and under different noise levels. Moreover, on the naturally noisy RefCOCO/+/g datasets, RG-DINO improves grounding accuracy by up to 2.10% and surpasses the baseline trained with manually reviewed annotations on four out of five test splits. Code and data will be released at this https URL.

---


### 275. [QuorumGuard: Architecture, Verification, and Governance for Asynchronous Multi-Agent Consensus in Autonomous Systems](https://arxiv.org/abs/2612.21296)

**<font color=#1a73e8>作者：</font>** Mohammed Kamran Syed, Anudeep Rentala, Somesh Rahul 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Autonomous network and distributed systems increasingly orchestrate multi-stage Large Language Model (LLM) agent committees for incident diagnosis, telemetry auditing, and code verification. Waiting for synchronous $N$-of-$N$ barriers inflates P95 latency, whereas classical $k$-of-$N$ fast quorums fail because agent completion time $T_i$ and correctness $1 - \varepsilon_i$ covary positively ($\mathrm{Cov}(T_i, 1 - \varepsilon_i) > 0$): zero-CoT guesses and shared echoes arrive first, while verified checks arrive in the tail. We prove for $|C| \ge 2$ options (Theorem 1) that static $k$-of-$N$ quorums cross a critical ratio $\phi_{\mathrm{crit}}(\theta)$ below which false consensus converges to probability $1$ as $N \to \infty$ and compounds across $M$-stage DAGs (Theorem 2). We present QuorumGuard, integrating: (1) pre-commitment semantic entropy verification ($H_{\mathrm{ans}}, \Delta$), avoiding a $70\times$ post-generation collapse; (2) provenance-DAG quorum governance ($N_{\mathrm{eff}}$), deduplicating correlated echoes; and (3) token-bucket priority dissent boosting ($\mathrm{Priority} = -10$ at 8-token quanta) with three-path risk and preemptive-resume M/G/1 bounds (Theorem 3). Validated on an Apple M5 Pro (48 GB) PyTorch MPS prototype ($\le 28.5$ GB sequential tier isolation) across Qwen2.5-3B/7B/14B-Coder, cross-family SmolLM2-1.7B+Granite-3.1-8B, QuorumBench-50, CRUXEval-50, a 450-request quantum simulator, and a live concurrent KV-cache server, QuorumGuard improves QuorumBench-50 joint accuracy by +44.0 points (72.0% vs. 28.0%) and CRUXEval-50 by +30.0-40.0 points, cuts P95 latency by $3.14\times$-$3.67\times$, and compresses live server straggler waits by $11.74\times$.

---


### 276. [LatentJoin: Subspace RoPE-Phase Repair and Spectral Anomaly Governance for Fork-Join KV Reuse in Autonomous Network Agent Systems](https://arxiv.org/abs/2612.21308)

**<font color=#1a73e8>作者：</font>** Mohammed Kamran Syed, Anudeep Rentala, Somesh Rahul 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Autonomous network and distributed-systems operations increasingly rely on fork-join multi-agent Large Language Model (LLM) workflows: parallel worker agents start from one shared incident prompt, inspect separate telemetry or configuration files, and merge their findings at a verifier node. Re-reading the merged context from raw tokens wastes compute, yet reusing precomputed Key-Value (KV) caches on Multi-Head Latent Attention (MLA) models raises three architecture, verification, and governance challenges. Shifting a worker branch in Rotary Position Embedding (RoPE) space breaks its earlier attention to the shared prompt and omits sibling attention. Existing repair methods such as CacheBlend unpack MLA's 512-dimensional cache vectors into per-head tensors, multiplying memory and network traffic by 8.89x (measured on 16-head DeepSeek-V2-Lite) and analytically up to 71.11x on 128-head DeepSeek-V3. Accepting remote KV caches also exposes the verifier to HijackKV poisoning, where hidden upstream directives steer decisions despite clean visible text. We present LatentJoin, a fork-join MLA architecture that repairs caches directly in compressed 512-dimensional space and enforces pre-load governance through a Spectral Latent-Cone Guard. Across 50 multi-agent triage and forensics tasks on DeepSeek-V2-Lite-Chat, LatentJoin speeds up single-node join Time-to-First-Token by 4.05x (4.28x on systems triage) while matching or beating CacheBlend in perplexity, KL divergence, and fact recall with 8.89x less KV memory. Over a live two-node TCP link, LatentJoin runs 6.38x faster than CacheBlend at 2K tokens and 10.41x faster at 4K tokens. Against standard, stealth, and scalar-damped adaptive HijackKV attacks, its Layer-3 Spectral Guard reduces attack success from 90%-95% to 0.0% with 0.0% false positives in 1.40 ms.

---


### 277. [Temporal Evidence Structuring for Long-Video Question Answering](https://arxiv.org/abs/2612.21316)

**<font color=#1a73e8>作者：</font>** JungKyoo Shin, Eunwoo Kim  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Long-video question answering (QA) often depends on evidence that is sparse, recurrent, or distributed across long temporal intervals. Recent methods improve visual evidence access by selecting, compressing, or retrieving observations for a vision-language model (VLM), while the accessed observations are typically provided without an explicit event-level temporal structure. We introduce Temporal Evidence Structuring (TES), a training-free inference framework that constructs a query-conditioned temporal evidence trace before answer prediction. TES extracts three lightweight appearance-derived cues from a candidate frame sequence, local change, long-range recurrence, and within-segment appearance variation, and verbalizes them as a compact temporal prompt. Conditioned on this prompt, the first VLM pass organizes question-relevant observations chronologically and distinguishes repeated occurrences. The second pass then predicts the answer from the same input frames together with the constructed evidence trace. TES consistently improves inference across multiple VLMs on three long-video QA benchmarks. These results show that an explicit temporal evidence representation complements visual evidence access by representing event order and recurrence.

---


### 278. [Sequential Reasoning in Ophthalmology using Large Language Models](https://arxiv.org/abs/2612.21321)

**<font color=#1a73e8>作者：</font>** Fares Antaki, Sean T. Berkowitz, Ariel Yuhan Ong 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) achieve high diagnostic accuracy on static vignettes, but their performance when independently acquiring clinical information remains uncertain. We evaluated 9 LLMs in 3 capability tiers on 100 published ophthalmology vignettes adapted for sequential encounters, comparing single-agent reasoning with a domain-adapted, role-structured Microsoft AI Diagnostic Orchestrator (MAI-DxO) across 6 information-access and budget conditions, and benchmarked unbudgeted performance against 10 closed-book ophthalmology trainees using the same frozen gatekeeper and judge. Pooled accuracy increased from 90.3% with single-agent reasoning to 93.2% with unbudgeted MAI-DxO (risk difference [RD], +2.9 percentage points [95% CI, +0.8 to +5.0]; P = .007), driven by open-weight models (85.3% vs 93.3%; RD, +8.0; P < .001). Composite clinical scores remained similar (P = .32), whereas mean pre-diagnostic expenditure rose by $40.30 (+10.9%; P < .001). Accuracy rose from 33.3% (presenting complaint) to 69.2% (history; P < .001) and 89.6% (bedside examination; P < .001), with diminishing returns from ancillary testing (91.0%-93.2%) despite rising costs (all P < .001). Compared with trainees (79.5% accuracy; composite score, 15.78; mean pre-diagnostic expenditure, $322.32), 5 of 9 single-agent models (range, 79.0%-97.0%) and 7 of 9 unbudgeted MAI-DxO models (range, 87.0%-97.0%) achieved significantly higher accuracy (P <= .04), all 9 achieved higher composite scores (P <= .006), and 3 of 9 in each arm incurred significantly higher expenditure (P <= .04). Overall, history taking and bedside examinations drove most diagnostic performance, role-structured prompting primarily benefited lower-baseline models, and most LLMs outperformed ophthalmology trainees in this text-based simulation, supporting prospective validation of budget-aware sequential workflows in clinical settings.

---


### 279. [Swarms as Hot Molecules: A Thermodynamics of Agentic Communication](https://arxiv.org/abs/2612.21331)

**<font color=#1a73e8>作者：</font>** Alán Aspuru-Guzik, Varinia Bernales  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Agents that build software together must talk, and every word they exchange is paid for in tokens. Little is known about what their messages carry or what they cost. Here, in the second letter of our series on software thermodynamics, we extend the theory from one agent to a swarm and read the swarm as a hot molecule: the agents are its atoms, their messages are its interactions and the record of who wrote to whom, and when, is its trajectory. We measure the information of a message with Shannon's guessing experiment and, from the cybernetic temperature that Mandelbrot defined for a message, derive an agentic temperature, the tokens an agent generates for each nat of information it delivers. Reviewers and queues act as Maxwell's daemons, whose decisions have a price in tokens per bit. We test these ideas on one month of the messages of a working swarm of 21 to 36 coding agents. From senders, receivers and times alone, the 21 agents of its core formed a molecule of 40 bonds, and those bonds broke and re-formed as agents joined and rules changed. A landed change, one accepted into the main line, cost between 2,900 and 3,400 tokens of messages, and a reviewer's verdict about 35,000 tokens a bit. Messages of a fixed format were longer than free text, but they drew replies, whereas free text more often ended the exchange. A limit on length cut the median request by two thirds, and 97 per cent of requests were still answered. Our tools can be extended to any agentic swarm.

---


### 280. [Probing clinical decisions of large language models with adaptive triplet comparisons](https://arxiv.org/abs/2612.21334)

**<font color=#1a73e8>作者：</font>** Fabian Kabus, Amal Abed, Daiana Stolz 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Clinicians draw on similar cases when making decisions. To examine what makes cases similar to large language models, we ask which of two patient profiles more closely resembles a reference profile and fit a statistical model linking decisions to combinations of clinical variables. As decisions accumulate, the statistical model guides us toward comparisons that can clarify which combinations affect decisions. Using synthetic cases of multiple sclerosis and chronic obstructive pulmonary disease, this adaptive approach uncovered more complex decision behaviour than random selection. It also revealed differences across models and showed that associations with a disability score often persisted even when models were told to disregard it. The method provides a way to compare how models consider combinations of clinical variables and test whether instructions in the prompt affect the decision behaviour.

---


### 281. [Vidi3: Toward Fine-grained Perception for Video Understanding and Creation](https://arxiv.org/abs/2612.21337)

**<font color=#1a73e8>作者：</font>** Vidi Team, Dawei Du, Duoyun Zhou 等 48 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent frontier models can plan, use tools, and execute complex workflows, but their fine-grained spatio-temporal perception of video remains limited. We introduce Vidi3 for video understanding and creation, centered on video parsing (VP): converting raw video into structured audiovisual representations, including identity-consistent tracklets for person and non-person objects, shot boundaries and summaries, and speaker-attributed, time-aligned transcripts produced through diarization and automatic speech recognition. Together, these outputs describe who and what appears, where and when they appear, and who says what, providing reusable perceptual evidence for frontier agents. We introduce VUE-VP to evaluate the accuracy of tracklets, identity consistency, shot structure, and speaker-attributed transcription. Vidi3 outperforms Gemini 4 Argon and GPT-6 Astra across all five visual parsing metrics. For temporal retrieval (TR) and spatio-temporal grounding (STG) proposed in previous Vidi releases, Vidi3 achieves 54.19 IoU AUC on VUE-TR-V2 and 46.23 vIoU on VUE-STG, exceeding both frontier baselines and improving over the published Vidi2.5 results by 4.57 and 7.59 points, respectively. We further adapt Vidi3 to short-drama understanding through supervised fine-tuning and reinforcement learning for reasoning about characters, dialogue, and narrative events. We also integrate its perception capabilities into an agentic video-editing system, where a frontier agent coordinates Vidi3 and editing tools to complete complex user requests. These contributions connect fine-grained audiovisual perception, narrative reasoning, and tool use for video understanding and creation.

---


### 282. [Combining Linguistic Priors and Semantic Constraints for Low-Resource Swahili Speech Recognition](https://arxiv.org/abs/2612.21339)

**<font color=#1a73e8>作者：</font>** Hyunjoo Cho, Younghee Jeong, Mohamed Khattab 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Low-resource Automatic Speech Recognition (ASR) remains a significant challenge due to the limited availability of annotated speech data and high acoustic variability. In this study, we fine-tune a pre-trained multilingual XLSR-53 model on Swahili Mozilla Common Voice. On continuous read speech (Swahili Bible), decoding with a 5-gram KenLM language model as a linguistic prior reduces Word Error Rate (WER) by 34% relative to greedy decoding (31.79% to 20.98%). The same language model degrades performance on noisy, isolated digit utterances, where mapping hypotheses to the closed digit vocabulary is more effective: Levenshtein matching reaches 20.20% WER, while a multilingual MiniLM embedding mapping reaches 44.37%. We also report an exploratory LoRA experiment on a smaller wav2vec 2.0 Base model (54.29% vs. 24.53% WER for full fine-tuning), where the change of backbone confounds the comparison. We present this work as an empirical case study of decoding strategies in low-resource ASR rather than a unified end-to-end architecture.

---


### 283. [VLE-Quant: Accurate Quantization of Vision-Language Encoders via Diversity-Aware Calibration and Representation Preservation](https://arxiv.org/abs/2612.21345)

**<font color=#1a73e8>作者：</font>** Minjun Kim, Jeongin Yun, Jongjin Kim 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> How can we accurately quantize a reusable Vision-Language Encoder (VLE) model? VLEs are image encoders in CLIP-like dual-encoder frameworks trained on paired image-text data, which commonly adopt ViT architectures. Unlike task-specific models, a VLE is reusable across diverse downstream tasks and Vision-Language Models (VLMs), which makes quantization particularly valuable for efficient deployment and end-to-end VLM compression. However, VLE quantization remains under-explored as most prior work considers VLEs only within VLM compression, either directly applying LLM-oriented heuristics or retaining VLEs at full precision.
In this paper, we conduct a systematic study of VLE quantization, covering problem definition, evaluation design, calibration dataset selection, and an accurate algorithm. To capture VLEs' reusable role, we evaluate three complementary axes: intra-domain fidelity, cross-domain generalization, and multi-modal integration. We show that VLE quantization is highly sensitive to calibration data and that semantically diverse samples yield stronger performance. Our analysis further indicates that VLE quantization should build upon ViT quantization methods while addressing three additional challenges concerning calibration dataset coverage, cross-modal compatibility, and representation preservation. Based on these observations, we propose VLE-Quant, a two-stage framework that first selects diverse calibration samples and then refines quantization parameters via vision-language alignment and representation distillation. Extensive experiments show that VLE-Quant achieves the state-of-the-art performance outperforming existing methods.

---


### 284. [PostScore: Measuring Incident Postmortem Quality and Its Relationship to Future Incident Rates](https://arxiv.org/abs/2612.21360)

**<font color=#1a73e8>作者：</font>** Luan Pham, Minghua Ma, Chetan Bansal 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Postmortems are the artifacts through which teams learn from failures, yet no framework exists for assessing their quality. On a decade of incident records at Microsoft, we find that the learning content migrates across postmortem fields, and a completed field merely indicates that text was entered, not that the analysis is sound, so any proxy keyed to fields tracks authoring convention rather than analysis quality. We propose PostScore, a quality assessment framework for incident postmortem data. PostScore applies a thirteen-dimension anchored rubric under the FACT pillars (Facts, Analysis, Clarity, Transfer), scoring each dimension in an independent judge call under a three-valued sufficiency gate, and reduces the per-dimension scores to a quality composite. Across three LLM judge families, the PostScore composite is stable (Pearson $r \geq 0.85$) and 7 of 13 dimensions reach good agreement. PostScore cites evidence consistent with a human-curated dataset and resists the order and length biases that affect LLM judges. Within the same team, a one-step rise in the PostScore composite at quarter $q$ is associated with a 34% lower incident rate at quarter $q+1$, while proxies return null estimates on the same data. Finally, on 300 public postmortems from 60 organizations, PostScore detects inconsistencies such as conflicting durations or root causes.

---


### 285. [ECHO-AI: An RTMS-Powered Multimodal In-Meeting Assistant with RAG and Vision-Language Grounding for Clinical Tele-Education](https://arxiv.org/abs/2612.21374)

**<font color=#1a73e8>作者：</font>** Qianyi Li, Binglin Zhou, Ranjit Paintal 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Project ECHO (Extension for Community Healthcare Outcomes) connects specialists with community clinicians through case-based tele-education. During a live session on medications for opioid use disorder (MOUD), for example, participants may need to clarify a shared slide, recall a facilitator's earlier explanation, or consult relevant medical literature. Existing meeting assistants provide access to meeting content but lack integrated biomedical retrieval. We present ECHO-AI, a multimodal in-meeting assistant designed for clinical teleeducation within Project ECHO. ECHO-AI integrates real-time screen and speech capture with retrieval from PubMed and prior ECHO sessions, supporting both text and voice questions. Its evidence routing mechanism selects relevant sources, abstains from answering visual questions when screen content is unavailable, and checks PubMed identifiers against retrieved references. A separate web interface supports literature questions outside meetings. We evaluate ECHO-AI through objective metrics, LLM-as-a-judge, and human feedback. The results demonstrate the benefits of source-aware routing and suggest that ECHO-AI is a usable and educationally valuable in-meeting aid.

---


### 286. [DriveDistill: A Unified Distillation Framework for Real-Time Autonomous Driving with Vision-Language-Action Models](https://arxiv.org/abs/2612.21380)

**<font color=#1a73e8>作者：</font>** Xiangyu Huang, Zhenlin Hua, Qiaoan Shen 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-Language-Action (VLA) models enable autonomous driving with interpretable language reasoning, yet their computational demands hinder real-time deployment. We introduce DriveDistill, a unified distillation framework that preserves driving and reasoning capabilities in lightweight student models while decoupling time-critical action prediction from optional post-hoc language generation. Validated across two structurally distinct VLAs, SimLingo and OmniDrive, DriveDistill achieves 4.5x and 8.1x faster vision-language inference, respectively, while accelerating vision-only driving by up to 60.4x and 12.3x relative to full teacher inference. On Bench2Drive benchmark, the distilled vision-only SimLingo retains a driving score of 87.08 versus 87.75 for the teacher, achieving real-time inference at 17.48 ms/frame while allowing post-hoc language explanation. Similarly, on nuScenes, the distilled OmniDrive maintains competitive planning performance while improving language commentary quality. These results establish DriveDistill as a generalizable framework for efficient autonomous driving across diverse VLA architectures while retaining comparable driving and language capabilities.

---


### 287. [Structured Category-wise Selective On-Policy Distillation](https://arxiv.org/abs/2612.21381)

**<font color=#1a73e8>作者：</font>** Yuhan Liu, Lichao Ni, Shuaishuai Zu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> On-policy distillation (OPD) aligns teacher and student predictions on student-generated prefixes. Token-level objectives couple two decisions: how much probability to assign to a semantic category and how to distribute that probability among tokens within the category. We find that reducing within-category disagreement can worsen category alignment. We propose Structured Category-wise Selective On-Policy Distillation (SCS-OPD), which uses category alignment for the main update. For each auxiliary pack, we compare two trial updates from identical model parameters and optimizer states. We retain the within-category residual only when adding it lowers the post-update category loss relative to the category-only trial. Across three training seeds, SCS-OPD achieves higher mean accuracy than both Reverse-KL OPD and EOPD on all four mathematical reasoning benchmarks (AIME24, AIME25, AMC23, and MATH500). On Qwen3, gains range from 0.4 to 2.8 percentage points over Reverse-KL OPD and from 0.7 to 3.2 points over EOPD. Compared with including every residual, selective gating yields higher mean accuracy in 15 of 16 benchmark-grouping comparisons and all 20 benchmark-weight comparisons. The trials and auxiliary update add 15.5% to the time required for rollout and the main update.

---


### 288. [One Adapter per Token: Plug-and-Play Multi-Concept LoRA Composition on Multimodal Diffusion Transformers](https://arxiv.org/abs/2612.21383)

**<font color=#1a73e8>作者：</font>** Yerin Yoon, Ho Bae  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> A LoRA adapter teaches a text-to-image model one new subject from a few photos, then loads and unloads without a trace. Creators train and share such adapters across companies and open communities, so generating one learned subject is easy. Generating two or more learned subjects in one image still fails: traits leak, positions go wrong, and identities drift. On the strongest open backbones, blending the adapters at tuned ratios only rescales each subject's update. Every token still receives every adapter. We reframe composition from blending adapters to binding, assigning each prompt word and each image patch to at most one owning concept. Three findings ground the binding. First, two adapters' updates collide rather than mix when summed on the same token, and the collision grows with training. Second, no tested merge weight escapes: an update below its trained strength loses its subject. Third, in the tested settings the base model, not the adapters, sets where each subject stands, as routing moves a subject less than a new seed does. From these findings we propose Token-Wise Exclusive LoRA Routing (TWLR), a generation-time binding with no retraining and no user-drawn layout. We also enable plug-and-play over a loaded LoRA library through the same binding. The prompt alone picks which adapters act, and adapters it never names never touch the image. On the MMDiT backbone FLUX, TWLR outperforms or matches every training-free composition method we test, on Qwen-Image it beats merging, and its Random Split configuration delivers most of the gain at 1.26x merging's cost.

---


### 289. [LaboroAI at LLMs4OL 2026 Tasks Flagship and Reuse: Less is More for LLM-based Ontology Learning](https://arxiv.org/abs/2612.21402)

**<font color=#1a73e8>作者：</font>** Xinyi Zhao, Jiachen Xu  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> This paper presents team LaboroAI's participation in the LLMs4OL 2026 Challenge, covering the Flagship task (end-to-end ontology learning from text) and the Reuse task (extending a given seed ontology). Both systems share one deliberately simple design: a single LLM call per document, grounded by few-shot exemplars retrieved from the training pool, followed by deterministic symbolic post-processing. We evaluated a range of more complex alternatives, including decomposing the task into specialist passes, LLM self-critique, and ensembling over model and prompt variants, and none outperformed the simple system on held-out data. Our best submissions achieved test exact graph similarity of 0.6440 on the Flagship task and 0.6989 on the Reuse task. We additionally perform a systematic ablation study across both tasks and analyze the remaining error modes.

---


### 290. [Efficient Reward Manipulation Attacks against GRPO under RLVR](https://arxiv.org/abs/2612.21403)

**<font color=#1a73e8>作者：</font>** Mo Lyu, Chenye Yang, Lifeng Lai  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Group Relative Policy Optimization (GRPO) is increasingly used for post-training language models using reinforcement learning with verifiable rewards (RLVR). A natural question is whether GRPO is robust to adversarial attacks. We consider a targeted reward-manipulation attack in which an adversary changes a limited number of ground-truth answers, thereby changing verifier rewards. We focus on unclipped GRPO with binary rewards under a log-linear policy model and characterize its stationary conditions. We then convert attack design into grouped discrete vector selection: each possible answer change contributes a correction to the GRPO reward force, and the attack selects corrections that match the residual force at the target. We develop a convex relaxation with randomized and conditional-expectation rounding. Our analysis provides exact error decompositions, additive approximation bounds, and high-probability concentration guarantees. We then provide numerical examples illustrating finite-step endpoint movement, sensitivity to attack budget and sample size, target- and true-answer probabilities, and clean-answer quality under explicit white-box, log-linear, fixed-pool assumptions. We also apply the attack to a language model linearized around its weights, showing it could move Qwen2.5-0.5B-Instruct much closer to the target than random poisoning.

---


### 291. [ST-DAG: Verified State-Transition DAG for Efficient Agentic Reinforcement Learning Rollouts](https://arxiv.org/abs/2612.21412)

**<font color=#1a73e8>作者：</font>** Haoyuan Xu, Xinyan Ma, Xiaohan Wang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Execution of stateful tools across multiple rollouts for the same task is a major serving cost in agentic reinforcement learning (RL). Existing caching methods either restrict reuse to stateless calls or require identical tool-call histories, missing reuse opportunities when different histories reach equivalent tool-relevant states. We present ST-DAG, a tool-serving system that accelerates agentic RL rollouts by organizing sibling rollouts into a shared directed acyclic graph of verified state transitions. For each tool call, ST-DAG reuses a recorded transition only when the current environment satisfies its state conditions. ST-DAG combines directly indexed full-state records with local-state records derived through runtime read/write tracking and merges concurrent requests for the same transition, allowing one execution to serve multiple rollouts. It stores a transition for reuse only after a verification run on an isolated state copy reproduces the tool result and updated state produced by the real execution. Across six benchmarks, ST-DAG achieves tool-serving speedups of up to 3.958x over no cache and 1.697x over exact-history caching baseline, with no degradation in RL rewards. Scaling experiments further show that both replay rate and tool-serving speedup increase with the number of sibling rollouts, indicating that ST-DAG delivers greater efficiency gains as rollout generation scales.

---


### 292. [Lost in Translation: Bridging What and Where in Reasoning Segmentation](https://arxiv.org/abs/2612.21425)

**<font color=#1a73e8>作者：</font>** Fei-Ni Kuo, Zheng-Lin Wu, Jian-Yu Jiang-Lin 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent reasoning segmentation methods combine multimodal large language models (MLLMs) with promptable segmenters. However, their reasoners often lack direct supervision for query-relevant attributes and relations, while their segmenters can be misled by imprecise box prompts into selecting a different instance or a larger object containing the target. We propose GR-SSD to ground target selection in explicit scene evidence and preserve target identity and granularity during segmentation. The reasoner constructs a query-conditioned scene graph of localized objects, attributes, and relations, then reasons over it to predict target description-box pairs. We jointly optimize graph generation and target prediction using graph rewards for object grounding, attribute discrimination, and relation correctness alongside target-prediction rewards. The Semantic-Spatial Decoupling (SSD) decoder initializes queries from target descriptions and uses box geometry only as soft spatial guidance, without encoding the boxed region as a visual exemplar. Experiments show that GR-SSD achieves state-of-the-art test gIoU of 77.1 on ReasonSeg and 59.5 on ReasonSeg-X. Under matched evaluation settings, it exceeds the best prior results by 9.4 points on ReasonSeg and 5.3 points on ReasonSeg-X compositional queries. Further analyses demonstrate the complementary benefits of scene-graph-guided reasoning and SSD.

---


### 293. [LangState: Evaluating What Multilingual Agent Memory Keeps After a Correction](https://arxiv.org/abs/2612.21429)

**<font color=#1a73e8>作者：</font>** Shivam Negi, Arpit Rawat, Rashi Jain 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> An AI assistant can report a corrected fact while omitting another fact that still applies. It can also give the right answer after a correction takes effect even if it applied the change too early. LangState provides two sets of multilingual test cases to detect these failures. In 48 held-out episodes with English, Hindi, and Spanish source texts, automated judges rated both A-MEM and Mem0 1.0.11 correct on every updated fact. A-MEM included the unchanged fact in all 48 answers and Mem0 included it in 37. The memory records showed that ten of the missing facts were never stored and one was overwritten before retrieval. In a separate test of 48 variants of four English-Hindi timelines, Mem0 1.0.11 passed 41 branches and Mem0 2.2.1 passed 47. In a post hoc analysis, we rescored the older release using only the final temporal probe and the unchanged fact. All 48 branches passed. The release includes the test cases, scored answers, and a script to reproduce both sets of scores.

---


### 294. [Subtext: Condensing and Serving Knowledge for Data Agents at Tencent WeData](https://arxiv.org/abs/2612.21432)

**<font color=#1a73e8>作者：</font>** Yuxiang Wang, Haonan Wang, Haozhe Feng 等 19 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> At Tencent, we deploy data agents that use large language models (LLMs) to interpret natural language queries, autonomously retrieve, analyze, and process data in the enterprise data warehouse, and directly generate business insights. However, enterprise data rarely makes explicit the business semantics and metric conventions required for an LLM to map an underspecified query to the appropriate tables, columns, and computation logics. We present Subtext, an AI-native knowledge base for data agents that organizes enterprise data knowledge into a progressive four-layer structure comprising table-level augmented metadata, column-level augmented metadata, profiling data, and lineage data. To construct the augmented metadata for tables and columns, Subtext synthesizes business semantics from ad hoc SQL queries through a Map-Reduce pipeline. We construct profiling data by inferring semantic types and statistically characterizing column values, thereby enabling agents to formulate executable predicates and identify valid operations. We extract lineage data from production SQL queries by combining abstract syntax tree analysis with LLM-based reasoning. We further distill three insights from industrial practice: knowledge should align with each stage of the workflow, retain only decision relevant content, and be represented as concise semantic text suitable for LLM reasoning. To update knowledge efficiently at warehouse scale, Subtext adopts selective recomputation, which consolidates recurring evidence into classes and triggers record refreshes as these classes evolve. Subtext improves execution accuracy for every evaluated agent, with average relative gains of 60.58% and 52.08% across three baselines on WeSQL and Spider 2.0 Lite. In production, Subtext has operated continuously for 18 months and enriched 8.7 million tables.

---


### 295. [WorldEdit: Agents Edit the Weights, a Differentiable World Model Checks and Refines Them](https://arxiv.org/abs/2612.21440)

**<font color=#1a73e8>作者：</font>** Jia Luo, Jiaqi Bai  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> A control policy trained on one robot usually fails on a changed one. Two recent ideas repair such a policy from opposite ends: language-model agents that edit its weights, and gradient-based optimisation through a learned, differentiable world model. WorldEdit combines them. Agents write short edit programs for the source policy. A world model, relabelled from the source robot and fine-tuned on twenty seconds of target data, checks their hypotheses about the target's interface without a simulator step, ranks every program in imagination, and supplies gradients. We move a Unitree Go2 walking policy to eight changed quadrupeds in MuJoCo with 30,000 simulator steps per run. After a third of that budget WorldEdit reaches 70% of the source return, against at most 50% for agents alone, gradient loops alone, CMA-ES and a random-edit control; a replication on fresh seeds, read by rules fixed in advance, reproduced all five claims it tested. Not everything holds up: given the whole budget, training from scratch catches up (90% against 85%), on pure changes of dynamics random programs do as well as the agents, and one mixed target defeats the method in most runs. Unchanged on a Unitree G1 humanoid (six targets), WorldEdit reaches 61% after a third of the budget and 87% at its end (other methods: at most 33% and 35%). On a Sharpa Wave dexterous hand with 22 joints that turns an object in its fingers (seven targets) it reaches 62% and 79% (other methods: at most 49% and 62%), restores the source return on both interface targets in every run, and fails on an object of another shape. A brief side check found that the unchanged code also runs on four small systems that are not robots. All experiments are small and in simulation.

---


### 296. [Beyond Coding Agents: Deploying LLM Agents for Production Operations at WhatsApp](https://arxiv.org/abs/2612.21445)

**<font color=#1a73e8>作者：</font>** Aravindan Ilango, Miriam Pena, Iurii Chuiko 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Operating large-scale online services is costly and knowledge-intensive: failures cascade along service dependencies and across regions, often surfacing far from their cause, and diagnosing them requires correlating metrics, logs, and continuous code and configuration changes across fragmented tools. Large language model (LLM) agents that interleave reasoning with tool calls suit this iterative, evidence-driven diagnosis. Yet, although coding agents are widely adopted and studied, operations agents remain harder to deploy: they act on live production systems and lack readily available ground truth.
This paper presents WaOps, an LLM-based system for investigations and operations, deployed at WhatsApp, which serves more than three billion people through more than a hundred distributed services. WaOps investigates infrastructure alerts as they fire, handling thousands each month, and assists engineers with routine operational tasks. It maintains operational knowledge as version-controlled skills that run unchanged across agent harnesses, enforces platform-level safeguards through a dedicated agent identity, an audited execution environment, and human approval of high-risk changes, and converts recurring failures and engineer feedback into reviewed improvements.
In observational studies, WaOps produced an initial alert analysis within a median of about five minutes, and engineers consulted it on a third of the alerts they opened. Against independently built ground truths, it identified the exact root cause for 41% of alerts, or 65% including directionally correct diagnoses, and misled on only 4%, outperforming a general-purpose agent. Alerts on which engineers consulted it cleared 32% sooner at the median. We discuss limitations and distill lessons on portable operational knowledge, proactive investigation, platform-enforced safeguards, and self-improvement from recurring failures.

---


### 297. [Agentic-DocVQA: From Tool Use to Reliable and Evidence-Grounded DocVQA](https://arxiv.org/abs/2612.21446)

**<font color=#1a73e8>作者：</font>** Hiuyi Cheng, Xudong Xie, Teng Yihua 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Document Visual Question Answering (DocVQA) requires multimodal large language models (MLLMs) to locate and reason over information distributed across document pages and heterogeneous visual elements, including text, tables, charts, and figures. Despite recent advances, complex DocVQA requires more than direct image interpretation: agents must identify relevant pages and regions, select tools to extract and process evidence, preserve the provenance of intermediate observations, and control execution before answering. We introduce \textbf{Agentic-DocVQA}, a training-free, single-agent framework that organizes tool-augmented document understanding through four complementary mechanisms: \textbf{Explore}, which enables hierarchical document exploration and model-driven page selection; \textbf{Orchestrate}, which coordinates heterogeneous tools according to question requirements; \textbf{Ground}, which maintains a source-linked evidence ledger and supports evidence-answer consistency checking; and \textbf{Control}, which regulates execution through tool-call validation, duplicate suppression, budget management, and answer finalization. Together, these mechanisms establish a structured execution process without requiring additional specialized agents or model training. Experiments across three MLLMs and five DocVQA benchmarks show that Agentic-DocVQA consistently outperforms direct-answer baselines, achieving an average improvement of 5.0\% across all 15 model-benchmark combinations. These results demonstrate the effectiveness of systematically organizing agent execution for DocVQA.

---


### 298. [Reasoning, Planning, Action: Physical-structured reasoning and dynamic planning for Articulated Object Manipulation Policy Learning](https://arxiv.org/abs/2612.21448)

**<font color=#1a73e8>作者：</font>** Yixuan Han, Dan Wang, Xinrui Cui  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Manipulating articulated objects requires knowing what to manipulate, how it moves, and further, how it moves over time. Existing Vision-Language-Action (VLA) policies face challenges in articulated object manipulation due to the lack of physical articulation reasoning. In this work, we introduce ArtVLA, a VLA framework that improves the success rate and robustness of articulated-object manipulation policies. To achieve this, we first conduct Structured Articulation Reasoning to recover part-level location and semantics from 2D observations, and then estimate the articulation parameters of the movable part. Leveraging this innovation, our Articulated Dynamic Planning queries these parameters with a sequence of instruction-conditioned future signed joint-angle offsets, producing a dynamic geometric flow. Then, we encode the resulting dynamic plan together with observations, language, proprioception, and action tokens in a unified autoregressive Transformer, to learn a manipulation policy. To evaluate generalization across objects, we build PartNet-Mani, a simulation benchmark generated by an automated pipeline. On the RoboCasa365 articulated subset and PartNet-Mani, ArtVLA raises success by about 14 percentage points over the baseline and shows better training efficiency.

---


### 299. [Humor Tax: Post-Training Improves LLM Humor But At What Cost?](https://arxiv.org/abs/2612.21459)

**<font color=#1a73e8>作者：</font>** Killian Dunne, Jatin Agrawal  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Does post-training impose a measurable "humor tax" on language models? We start by separating three outcomes often conflated in humor evaluation: failure to produce a usable joke, funniness conditional on a valid attempt, and the repetition of responses elicited by the same prompt. Eleven open checkpoints spanning Tulu 3 and OLMo 3.1 training sequences, a Qwen2.5 base-instruct pair, and a same-base Llama-Tulu comparison generate repeated samples for 100 constrained clean and dark prompts. We use a human study of 2,330 pairwise judgments from 64 raters to compare base and final checkpoints and calibrate an LLM judge. Its prespecified OLMo/Qwen endpoint contrast provides confirmatory evidence; the calibrated LLM tournament maps intermediate stages, while embeddings and structured annotations measure diversity. The confirmatory OLMo/Qwen final-minus-base win-probability difference, combining human votes with deterministic scores for unusable outputs, is +0.262 (95 percent CI [+0.192, +0.331]); the LLM judge favors later checkpoints on five of seven adjacent comparisons among valid attempts. Yet semantic diversity contracts on six of seven transitions, and template reuse often increases. Darker instructions increase content intensity, but we detect no systematic moderation of relative checkpoint effects. Chain-of-thought narrows diversity without improving humor, whereas persona modestly broadens it with model-specific quality effects. The measurable tradeoff is higher conditional quality accompanied by lower within-prompt semantic dispersion and some template convergence.

---


### 300. [Do Reasoning Models Learn When to Revise, or Only How Often?](https://arxiv.org/abs/2612.21468)

**<font color=#1a73e8>作者：</font>** Weihan Li, Shenghao Jiang, Yuhan Song 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Post-training makes reasoning models revise more often and solve more problems, leading to the prevailing view that reinforcement learning (RL) teaches models when to reflect. Yet revising more often is not revising when it matters. We test this view directly by measuring whether a model's propensity to revise follows the counterfactual value of revising at each reasoning boundary, and by decomposing every post-training stage into shift (revising more or less often everywhere), sharpen (stretching all differences together), and split (separating flawed from sound states). Only a split is a gain in when. Across six model lineages up to 32B parameters, imitation stages (SFT and distillation) consistently produce strong splits, whereas preference optimization fails to split on errors the text leaves unflagged and outcome-reward RL yields far smaller gains in discrimination, acting predominantly through shift or sharpening. We trace this to habit: before imitation, the state signals when revising pays, but the policy ignores it; after imitation, a skipped check is caught later, leaving outcome reward with no measurable signal about when. Consequently, adjustments reading no new state information cannot beat the best constant revision rate. Where a hidden-state readout finds value in a base model, steering elicits revision phrasing without an actual check, whereas a written cue recovers that value when it triggers genuine verification; thinking models re-check readily with nothing left to gain.

---


> [!TIP]
> 当前位于：**251-300**（第 6/10 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | **251-300** | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-486](./part-10.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
