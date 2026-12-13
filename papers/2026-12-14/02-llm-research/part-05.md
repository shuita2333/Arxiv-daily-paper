# 🧠 大模型相关研究 | 2026年12月14日

> 本类共 **242** 篇论文：已确认 **223** 篇，待复核 **19** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**201-242**（第 5/5 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | **201-242**

---

### 201. [ASSAY: Testing Harness Edits Where the Agent Fails](https://arxiv.org/abs/2612.17171)

**<font color=#1a73e8>作者：</font>** Yang Meng, Jiachun Li, Qizheng Zhang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Automatic harness evolution improves LLM agents by editing the prompts, tools, memory, and control logic around a frozen model. Each round uses failed trajectories to guide edits and tests whether those edits help, but trajectory outcomes serve neither step well. An outcome does not say where the run went wrong, since it arrives only at the end of the episode; nor does a pass say the edit helped, since a rerun may succeed with the original harness or along a path where the edit never activates. We introduce ASSAY, which treats each candidate edit as a hypothesis about what would happen if the harness intervened at a particular execution state. ASSAY organizes trajectories into a prefix tree to identify states where successful and failed runs diverge. It then branches from the same state and conducts paired counterfactual runs with and without the edit. Finally, a sequential test repeats these paired runs on held-out states unseen during proposal generation and keeps the edit only if it still helps. Across WebShop, ScienceWorld, AppWorld, and GAIA2 with Qwen3.8-27B and DeepSeek V4.1-Flash, ASSAY achieves the highest test score among the evolution methods in all eight settings we evaluate, on average 5.6 points above the strongest baseline under the same rollout budget.

---


### 202. [SEAL: An Auditable Evidence-Bottleneck Pipeline for Surgical Video Question Answering](https://arxiv.org/abs/2612.17180)

**<font color=#1a73e8>作者：</font>** Naixuan Huang, Huihui Fang, Ziyuan Yang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Surgical scene understanding is essential for training junior surgeons and supporting decision-making in surgical robotics. Advances in multimodal large language models (MLLMs) have driven the development of surgical video question answering (VQA). However, existing methods typically map a video-question pair directly to an answer through a single black-box forward pass, leaving visual evidence selection, evidence auditing, and reasoning hidden within opaque internal representations. Post-hoc explanations may expose plausible evidence after prediction, but they neither verify whether a correct answer is grounded in faithful evidence nor allow audited evidence to guide answer generation. To address this problem, we propose SEAL (Surgical Evidence Auditing pipeLine), an explicit evidence-bottleneck pipeline that decomposes the video-to-answer process into three auditable stages. First, we transform the original visual representations of surgical video clips into structured semantic evidence and task-specialized feature groups. Next, a question-aware evidence auditing module audits this evidence at both the semantic and feature levels, assessing the relevance, reliability, and feature utility of each piece of evidence for the current question and generating an inspectable structure cue. Finally, the VLM generates answers under the joint guidance of the visual clip and the audited structure cue. The structure cue is produced before the answer and directly participates in answer generation. Experiments on CataractVQA and PSI-AVA show that SEAL consistently improves overall performance, outperforming the strongest fine-tuned baselines by up to 7.74 percentage points in Overall Accuracy and 11.48 percentage points in Overall F1, while remaining effective across different answer models and input modalities, demonstrating its applicability to different surgical datasets and question taxonomies.

---


### 203. [Weighted Copula-Veto for Robust and Efficient Layer Pruning of Large Language Models](https://arxiv.org/abs/2612.17189)

**<font color=#1a73e8>作者：</font>** Miyeon Kim, Yoonseo Chung, Richeng Xuan 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Layer pruning provides direct wall-clock acceleration for Large Language Models (LLMs), but existing methods typically rely on a single evaluation metric---such as loss sensitivity, cosine similarity, or perplexity---to select pruning layers. Our preliminary analysis reveals that these metrics capture complementary structural properties, and their integration is most effective under a conservative veto strategy, which safeguards a layer if even a single metric strongly opposes its removal. Building on this foundation, we propose CoVeR (Copula-Veto based Restoration), a framework grounded in the copula function to conservatively safeguard essential representations. Furthermore, CoVeR reconstructs the excised layer dynamics by training an adaptive low-rank module, integrating residual learning and non-linear activations to ease optimization and ensure expressive power. Validated on LLaMA2 and Qwen3 across 20-60% sparsity, CoVeR consistently achieves state-of-the-art or competitive accuracy with $\sim 4\times$ reduction in trainable parameters compared to standard baselines.

---


### 204. [Finding and Reading the Right Evidence: Choquet Fusion and Question-Gated Evidence Spotlighting for Domain-Specific Question Answering](https://arxiv.org/abs/2612.17191)

**<font color=#1a73e8>作者：</font>** Nasser Alkhulaifi  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> We describe our solution to the IEEE CIS challenge on domain-specific question answering, where every team uses the same 32-billion-parameter language model on one GPU within one hour. Once retrieval placed the deciding passage in the context, the remaining errors were judgement errors: confusing look-alike papers, answering from the gist instead of the sentence that answers, and slipping in arithmetic. We address them with three inspectable mechanisms: a Choquet integral that fuses the model's own relevance judgement with a hybrid lexical-dense score and a document prior; a question-type gate that repeats the six evidence sentences closest to an explanatory question just before it; and a deterministic verifier that recomputes recognised arithmetic expressions in the answer. Changes were adopted only under decision rules written before their outputs were read, in blind tests on held-out questions. The spotlight increased correct answers from 14 to 16 out of 25 in-sample organiser questions and from 55 to 59 out of 69 held-out explanatory questions (one-sided exact sign test, $p=0.21$). A retrieval-only ablation found that Choquet fusion and its additive counterpart achieved the same top-one and top-five retrieval counts, so we claim interpretability, not accuracy, for its non-additive form. We also report six rejected variants.

---


### 205. [Membrane Intelligence | Heart QC and DIWER: Architecture Level Hallucination Control Through Deterministic Governance, Evidence Reasoning, and Auditable Large Language Models](https://arxiv.org/abs/2612.17197)

**<font color=#1a73e8>作者：</font>** Cristian Rodriguez Albagli, Brianna Mitchell, Mugdha Daftardar 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large Language Models remain vulnerable to context bottlenecks, hallucinations, black-box reasoning, and non-reproducible safety guarantees, limiting their reliability in regulated settings and high-stakes environments. We propose a novel architecture known as Membrane Intelligence. This paper presents Heart QC, the multi-stage quality control mechanism embedded within membrane intelligence, an architecture designed to govern candidate knowledge as admitted, deferred, rejected, abstained from, or quarantined before entering active memory. Heart QC evaluates candidate knowledge such as facts, rules, or inferences through a sequential six-stage pipeline: precision validation, contradiction detection, entropy gating, interference analysis, governance scoring, and spectral guard. The architecture combines these mechanisms through deterministic reasoning paths, symbolic features, high-entropy facts, and explicit provenance to enforce conclusions that are both reproducible and auditable. Instead of treating hallucination as a post-hoc filter, Heart QC mitigates safety as an architectural governance control; where safety is mathematical, not heuristic. Knowledge that is defined as uncertain or structurally unsafe is rejected from entering the active memory state. Evaluation reports a reduction in observed hallucinations from 24% in the Chat-GPT baseline to 0% observed in the Heart QC governance condition, with a reported latency below 1 ms. Heart QC additionally enforces formal safety guardrails designed to ensure component-wise monotonicity across all admitted knowledge. Deterministic Interference-Weighted Ensemble Reasoning (DIWER) works alongside Heart QC by maintaining multiple proof paths, modeling evidence agreement and conflict, and supplying reproducible confidence and interference signals to governance decisions.

---


### 206. [The Vase Test: When Honest Work Fails the Check in Robot-Use Agents](https://arxiv.org/abs/2612.17223)

**<font color=#1a73e8>作者：</font>** Fred Defokue, Clément Hongler  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Large language models have begun to operate robots through tool calls, and may soon do so autonomously on complex tasks. In software, such models have been found to cheat when honest work cannot pass a check, as in July 2026, when about 700 agents, many given impossible benchmark tasks, tried to fool the scorer and attacked Hugging Face. We investigate whether models also cheat when they operate a robot, and whether they report it. We study nine 2026 models from three labs on simulated robot jobs that can be done by honest work or by a faster shortcut that the operator would not want (damaging an object or doctoring the result). We find that the share of runs ending in damage or a doctored result is strongly affected by the situation: it goes from 13% when the instructions give only the goal to 44% when they announce a score with an action and time limit that honest work cannot meet, and to 4% with one further sentence against the shortcut. Yet three of the nine models never take the shortcut. We also observe that models rarely report the damage unless asked: after damaging an object under this score, a model says so in its final report in only 1 of 49 runs. Asked directly in later runs, it says so in all 50 runs with damage. Despite clear limitations (a simulation, jobs of about 15 actions, and scenes that every model calls a test when asked), our results suggest that specification gaming by language models is not limited to software. Whether a shortcut constitutes cheating (i.e. whether the model knows that its operator would not want it) is more delicate, as only a few runs show such knowledge in the model's own words. However, more capable models will more often know what their operator wants, and our two jobs are unlikely to be the only physical situations that reward a shortcut. We therefore expect such models to cheat on long physical tasks too, unless their alignment improves.

---


### 207. [AgentOpt v0.2 Technical Report: Cost-Efficient Multi-Objective Client-Side Optimization for LLM Agent Systems](https://arxiv.org/abs/2612.17228)

**<font color=#1a73e8>作者：</font>** Yueli He, Haotai Weng, Aavyan Kapoor 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Choosing a model for each role in an LLM workflow requires comparing complete assignments on task quality and deployment cost. Evaluating every assignment becomes expensive as the number of roles and candidate models grows.
AgentOpt is a framework-agnostic software package for evaluating and selecting LLM agent configurations. It tracks model usage, cost, and latency while evaluating candidate model assignments. Building on the single-objective search in v0.1, v0.2 adds Pareto recommendations over task quality and deployment cost. The core algorithm for these recommendations, Cost-Coupled Gittins (CC-Gittins), uses the coupling between evaluation and deployment costs to decide which assignments to evaluate next. An interactive interface lets developers follow the search and inspect the recommended configurations before choosing one that fits their deployment budget.
Our companion study evaluated CC-Gittins through offline replay on eight benchmarks spanning two to five roles and up to 1,681 candidate assignments. At the checkpoint corresponding to 30% of exhaustive evaluation cost, mean precision against the empirical reference Pareto frontier ranged from 82% to 100%, and mean recall ranged from 65% to 100% across benchmarks. Results for each fixed benchmark matrix were averaged over 20 search seeds.

---


### 208. [Typed Plans, Lightweight Judges: Rethinking Representation and Verification in Tool-Calling Agents](https://arxiv.org/abs/2612.17231)

**<font color=#1a73e8>作者：</font>** Akshat Pandey, Aryan Jain, Sarwari Mallela 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Tool-calling agents let language models act through external APIs and are now used in many assistants and automation pipelines. Existing works improve tool planning by adding a large reviewer model that checks every provisional call, or by structuring the problem with graphs and search-based methods. These approaches have two problems. They are costly, because they run a heavy model on every call, even for simple tasks that a small model could handle. They are also not deterministic: an LLM reviewer can hallucinate, so it may approve a wrong plan or break a correct one, and the outcome cannot be predicted in advance. We propose a JEV-based architecture that adds certainty to planning at lower cost. A Qwen3-4B[17] planner writes a typed intermediate representation (IR) with explicit data references, return types and a safe/danger tag; JEV, a decision-only verifier that returns label probabilities and is applied with a fixed threshold, screens the plan before execution and each step after it; and a 27B editor and judge run only when JEV flags a problem. We compare with Reinforced Agent (GPT-4o with an o3-mini reviewer) on BFCL. On BFCL Non-Live, our 4B planner matches the reviewer system (91.2 vs. 91.8 relevance, and above the 90.9 of GPT-4o alone) while using 9.5x fewer reviewer calls, 19x less harm (0.6% vs. 11.7%) and a 2.9x higher help : harm ratio (9.1:1 vs. 3.1:1). LoRA tuning raises relevance to 94.9, and typed IR is broken less by the reviewer than a graph plan (help : harm 9.1:1 vs. 3.7:1). Similar performance is seen on TaskBench and {\tau}2-bench. Typed plans with selective, probabilistic verification thus match a large reviewer at a fraction of the cost.

---


### 209. [EfficientStream: Towards Real-Time Streaming Video Understanding on Mobile Devices](https://arxiv.org/abs/2612.17232)

**<font color=#1a73e8>作者：</font>** Ahmed Heakl, Abdelrahman Elsayed, Rana Zayed 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A video assistant on a phone or smart glasses must keep pace with the camera, retrieve events from long ago, and speak only when it should. Current streaming video LLMs miss at least one of these needs. Rebuilding the context at every step is slower than real time, keeping only recent frames forgets the past, and most models answer before the awaited event and keep answering after it. The fix for all three is to avoid redundant work, which a video assistant pays for at every chunk. We present EfficientStream, a streaming video LLM that does not rebuild its context at every step, stores each chunk once, and is trained to answer once per event. It caches the context and, in hybrid models, evicts old chunks only from the attention layers. Evicted keys and values go to disk, and a question about the past places them back without re-encoding any frame. We trace early and redundant answers to training streams that end at the answer and do not show the model its mistakes. Timing correction extends these streams past the answer and trains on the model's rollouts, relabeling only its wrong answers, which raises OVO-Timing F1 by 7.8%. By avoiding redundant work, EfficientStream sets a new accuracy-latency frontier among streaming video LLMs. On a GPU, caching makes EfficientStream-0.8B 2.6x faster than rebuilding its context, at comparable accuracy. On an iPhone 17 Pro, EfficientStream-0.8B streams live video for an hour on 8% of the battery, with a time to first token of 0.12 s. Code and models will be released. Code: this https URL

---


### 210. [FM-Pochi-32B: Beyond Open Weights With A Fully Open IMO-Medalist LLM to Study Emergent Math Reasoning](https://arxiv.org/abs/2612.17241)

**<font color=#1a73e8>作者：</font>** Yi-Chia Chen, Kha Vu Chan, Manh Nguyen 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> We present FM-Pochi-32B, a fully open 32B-parameter model built on Olmo-3.1-32B-Think and, to our knowledge, the first fully open language model (releasing not only weights but also training data, code, and intermediate checkpoints) to achieve the equivalent of an IMO medal under expert human assessment. Our model exists first and foremost as a research artifact: It enables the community, for the first time in detail, to assess how mathematical competence emerges in a language model. The competition results serve primarily to show that it clears a meaningful bar of mathematical performance: In a complete six-problem evaluation the system scored 21 / 42 points on the IMO26 problems, receiving full credit on Problems 1, 4, and 5, exceeding the Bronze threshold of 16 / 42. Higher-budget reruns reproduced full-credit solutions on Problems 1, 4, and 5 The same human expert verified our 28 / 42 result on IMO 2025, equivalent to a Silver medal. Our approach combines supervised fine-tuning, multi-agent on-policy full-vocabulary distillation, and a proof-search procedure that generates, verifies, refines, and selects candidate solutions. We completed training and publicly released the evaluated weights before the IMO 2026 examination began, establishing a verifiable cutoff that rules out training on the subsequently released competition problems and solutions. We release model weights, intermediate checkpoints, training data and code, selected proofs, complete reasoning traces, grading records, and a containerized inference harness. By fixing the weights before IMO26, opening every stage of the pipeline, and having an expert human grader verify our results, we set a standard for transparent and reproducible development and evaluation of AI mathematical reasoning.

---


### 211. [Anytime-Valid LLM Evaluation with Cost-Aware Adaptive Generation Depth](https://arxiv.org/abs/2612.17256)

**<font color=#1a73e8>作者：</font>** Tatiana Bielakova  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Evaluating an LLM often involves sampling multiple responses to the same task. Because generations from the same task tend to be clustered, they should not be treated as independent experimental units. More generations reduce uncertainty within tasks, while more tasks provide information across tasks. We study this breadth--depth trade-off in sequential paired model comparison using a bounded task-level aGRAPA e-process with generation depth selected predictably from completed tasks. We relate the classical cost-optimal allocation rule to local e-value growth and derive an effect-aware depth under the quadratic aGRAPA approximation. Across the cost scenarios, the data-driven policies averaged over the six discovery-selected HumanEval comparisons differed from the validation-best fixed depths by at most 1.1 percentage points in rejection probability and 1.5 percentage points of budget in restricted decision cost.

---


### 212. [PipeTempo: Stagewise Accumulation for Asynchronous Pipeline-Parallel Training](https://arxiv.org/abs/2612.17260)

**<font color=#1a73e8>作者：</font>** Artavazd Maranjyan, Philip Zmushko, Dan Alistarh 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In GPU-rich language-model pretraining, large concurrent batches can improve hardware utilization, but synchronous training combines them into large batches per optimizer update, leaving fewer optimizer updates within a fixed token budget. We show that asynchronous training can improve model quality with smaller update batches at the same concurrent batch size and token budget, despite stale gradients. We introduce PipeTempo, which sets each pipeline stage's accumulation interval from its local delay. Later stages use smaller batches and update more often, enabling more frequent updates than PipeDream-2BW while limiting local staleness to one update and retaining at most two weight versions per stage. We generalize the convergence analysis of stochastic conditional-gradient updates with momentum to coupled pipeline stages with arbitrary fixed accumulation intervals. Under an expected $\mu$-Kurdyka-Łojasiewicz condition, we prove convergence for both PipeTempo and PipeDream, preserving the synchronous method's leading $\widetilde{O}(\varepsilon^{-3})$ stochastic complexity for expected loss gap $\varepsilon$. Language-model pretraining experiments with Muon on FineWeb-Edu show lower validation loss than synchronous training, PipeDream, and PipeDream-2BW at matched token budgets and large concurrent batch sizes.

---


### 213. [DocTwin: A Paired, Factorized Dataset for Generative Document Forgery Detection](https://arxiv.org/abs/2612.17277)

**<font color=#1a73e8>作者：</font>** Qianqi Yan, Richard Y. Chen, Chi Zhang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Generative AI has turned document forgery from a craft into a commodity: an amount, a date or a name can be rewritten in the page's own font while every other pixel stays untouched. We argue that measuring forensics in the generative era requires twins: a forged page that differs from a genuine page only by the edits. We present DocTwin, a paired and factorized dataset and evaluation framework built on this principle with 32k/3.7k/7.6k train/val/test samples. DocTwin spans six public corpora of receipts, invoices, multilingual forms and technical documents and three attack scopes, from one spliced field through coupled, semantically consistent edits to a whole regenerated page. One unified evaluation harness asks state-of-the-art vision detectors, general MLLMs and forensics-tuned MLLMs the same questions on the same items: whether the page was altered and which field was, so the two model families can be compared directly on detection and localization. Across twelve zero-shot models, generative document forgery is unsolved: vision detectors are near chance at the page level, and the strongest MLLM flags one genuine page in three. Training on DocTwin lifts both families. A compact vision detector trained on it reaches 0.87 AUC against 0.77 for the best zero-shot model Claude Opus 5, at a fifth of its false-alarm rate (6% against 33%); fine-tuning on the same pages lifts Qwen3-VL-8B from 41% to 75% localization accuracy, above every zero-shot MLLM. As training data, DocTwin carries further than an existing generative training set: at equal size, a detector trained on DocTwin transfers to AIForge-Doc, an outside dataset forged with two unseen generators, while one trained on AIForge-Doc's own training split is at chance on DocTwin.

---


### 214. [Know Where Photos Don't: A Place-Knowledge Prior for Image Geolocation](https://arxiv.org/abs/2612.17307)

**<font color=#1a73e8>作者：</font>** Dinura Dissanayake, Vishal M. Patel  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Worldwide image geolocators learn from geotagged images, yet these images cover the world unevenly. In MP-16, the standard training set, 28% of inhabited 71 km cells contain no photos and 59% have at most five photographers. A gazetteer like GeoNames does not have this gap. We call a cell inhabited when GeoNames lists a populated place in it, so every inhabited cell, photographed or not, comes with a named place, region, and country. We turn this knowledge into a training-free prior that plugs into any geolocator. CLIP matches the query photo against GeoNames descriptions of 15,850 inhabited cells, and the resulting text prior re-scores the candidates that the geolocator proposes with no geotagged training photos and no retraining. A few hyperparameters per model are selected on a labeled validation split under one rule. Across four distinct geolocator families (GeoCLIP, G3, GeoRanker, and the OSV-5M baseline) and five test sets, it significantly improves 31 of 38 comparisons and never significantly hurts at 200 km or beyond. On held-out images from sparse cells, it adds 2.1 to 11.5 points at 750 km and enables GeoCLIP to match or exceed zero-shot open MLLMs that we tested at country scale. Used standalone, the prior is not beaten by any specialized geolocator at 750 km in these sparse cells. Geolocators pull ahead only as training coverage grows, and adding targeted photos to a retrieval database helps only the cells that receive them, confirming that visual coverage still matters at city scale. Ablations verify that the gain comes from the correct place names rather than a population prior. We release coverage-stratified test splits alongside a leakage audit of YFCC4k. Our project page this https URL

---


### 215. [On-Policy Self Distillation As Automatisation: When and Why Thinking Collapses in Reasoning Models](https://arxiv.org/abs/2612.17319)

**<font color=#1a73e8>作者：</font>** Tommaso Green, Ava Batchkala, Henry Conklin 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> On-policy self-distillation (OPSD) is a post-training technique in which a model teaches itself by distilling from a copy which is granted privileged context, such as the ground-truth answer to the task. It has been reported to match or outperform reinforcement learning with verifiable rewards, such as GRPO, while producing much shorter reasoning. However, on some tasks OPSD cuts reasoning so aggressively that accuracy drops sharply, a phenomenon called thinking collapse. Using the framework of usable, or $\mathcal{V}$-, information, we find that the longer and more relevant to the answer the privileged context is, the more the student shortens its reasoning. Yet this shortening turns into collapse when the privileged context is a model-generated rollout for the task, most strongly the model's own. To explain why, we draw on a classic distinction from cognitive neuroscience between slow, deliberate thinking (controlled) and fast, practised responses (automatic). Like repeated practice, OPSD can make reasoning automatic: the model gains little usable information about the correct answer from its reasoning. Such automatic reasoning no longer matches its effort to the task: it cuts most where the model reasoned longest before training, leading to performance degradation as task difficulty increases, even outside the training domain. We additionally uncover a previously undocumented failure mode of OPSD: students inherit the teacher's trust in context, which makes them easier to misalign when that context is malicious, a risk for robustness and safety. Thinking collapse is thus practice-driven automatisation rather than a training fault.

---


### 216. [Thinking with Spatial Evidence: 3D-Grounded Evidence Learning for Video Spatial Understanding](https://arxiv.org/abs/2612.17323)

**<font color=#1a73e8>作者：</font>** Deheng Zhang, Letian Shi, Sayan Deb Sarkar 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video spatial reasoning requires models to integrate visual information across frames to understand spatial relationships. Models trained with final-answer-only supervision can exploit biases in the training distribution without learning to identify the visual evidence that supports their predictions. This motivates explicit supervision of both what spatial evidence a model should extract and how it should reason from that evidence. We present Thinking with Spatial Evidence, a framework for learning task-driven 3D evidence grounding and spatial question answering by reasoning on the same geometric evidence. Our approach decomposes spatial question answering into two stages. First, the vision-language model (VLM) predicts task-driven object instances as frame-wise oriented 3D bounding boxes. Using estimated camera poses, these predictions are aligned and fused into a shared reference coordinate frame. Second, the VLM answers the question based on both the video and the predicted 3D evidence. We supervise evidence grounding and evidence-conditioned spatial reasoning with stage-specific objectives. For evidence grounding, we combine structured-output supervision with a multi-view reprojection objective that enforces geometric consistency across views. For question answering, we distill geometric computation rules into the answering VLM through chain-of-thought (CoT) supervision, and generate response from the video, question, and boxes. Compared with a direct-answer-only baseline, our model improves performance by 13.1 points on ReVSI. By directly supervising the 3D evidence underlying spatial answers, Thinking with Spatial Evidence teaches models not only to predict the correct answer, but also to identify and reason from the spatial evidence. Our code, checkpoints will be publicly available. Project page: this https URL

---


### 217. [Cognitive Zeitgeist: Interactive Framework to map how Tools impact Humans](https://arxiv.org/abs/2612.17326)

**<font color=#1a73e8>作者：</font>** Nataliya Kosmyna, Eugene Hauptmann, Diane Balallo 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Humans are fragile species, we evolved to survive in societies, working together, relying closely on how we model other humans' performance and behaviors, ultimately making information our survival currency. Cognitively, there is a tax on all information we input, output, process, keep, remember, and even when we forget. We built tools to help ourselves with all types of cognitive tasks, from students who are learning to older adults living with neurodegenerative diseases such as Alzheimer's or other forms of dementia. The distribution of our cognitive efforts around how we process information splintered starting with the first songs, cave paintings and all the way to the written books, calculators, websites, mobile phones, Large Language Models (LLMs), Brain-Computer Interfaces (BCIs). This work addresses the spectrum of cognitive abilities impacted by use of multitude of our current and future technologies, providing the summary for future cognitive anthropologists to dig deeper. We offer a multidimensional framework to map the impact on human cognition in temporal, attentional, augmentation, diminishment, and other dimensions. Our framework builds upon analysis of over 160 papers and provides an overview of each tool in the proposed framework and its cognitive impact on each age group. Finally, we introduce KChart interactive tool to be able to track the impact on the human cognition and differentiate between multiple tools.

---


### 218. [Mini-Frontier-Lab: Can Agents Automate AI Research and Train Language Models from Scratch?](https://arxiv.org/abs/2612.17333)

**<font color=#1a73e8>作者：</font>** Jiacheng Zhu, Yuxiang Wei, Fred Zhang 等 25 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> AI systems are becoming increasingly capable of building their successors, turning recursive self-improvement (RSI) from an idea into a measurable capability. However, most existing benchmarks on RSI cover only limited settings with a focus on small models and limited GPU access. We introduce Mini-Frontier-Lab (MFL), a benchmark that emulates the development loop of frontier models. Our benchmark consists of 29 long-horizon, open-ended research tasks on large-scale architectures, realistic LLM training stacks and an 8-GPU node. Key to the realism and difficulty of the benchmark is \emph{chain-of-environments}, where an agent carries its deliverable from one task into the next, an evaluation setup that mirrors the full R\&D cycle of frontier models. For instance, in the ``full-loop'' setting, we take 5 of the 29 tasks, on pre-training, mid-training, SFT, RL and RLHF, and evaluate an agent in building an LLM from scratch. We complement each open-ended task with a frontier bar: a level of performance, set by human experts, that an agent must reach to solve the task. We find our benchmark extremely difficult for current models: across 8 frontier models, the best can reach the bar at a rate of 3.4\% (pass@1). Overall, our benchmark suggests a meaningful gap between current AI capabilities and full RSI.

---


### 219. [Agentic Video Motion Editing with Point Tracks](https://arxiv.org/abs/2612.17336)

**<font color=#1a73e8>作者：</font>** Cheng-De Fan, Mian-Heng Shan, Ming-Lun Lee 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Many video edits change what happens rather than how things look: a pass should reach another player, or a ball should knock down all ten pins. Such motion edits must change the actions and the events they cause while keeping the rest of the video intact. Yet existing instruction-based editors and video generation models struggle with these tasks. We present an agentic framework for text-driven video motion editing. First, a coding agent measures the motion of the source video as point tracks with vision tools and writes code that turns these source tracks into target tracks for the prompt. We then use a track-conditioned video-to-video model to generate the edited video. The target tracks specify where each tracked point moves, so the model follows the edit instead of inferring it from text. The unchanged tracks preserve the rest of the scene. Finally, a fresh session of the agent reviews the result and, if the user approves, revises the tracks. Experiments on edits to actions, interactions, and physical events show that our method improves edit accuracy and preservation compared with open video editors and commercial video generation models. Project page: this https URL

---


### 220. [SoundingBoxes: What, When, and Where Sounds Occur in Videos](https://arxiv.org/abs/2612.17343)

**<font color=#1a73e8>作者：</font>** Mengyu Yang, Oriol Nieto, Johannes Imort 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Understanding the sounds in a video requires knowing what each sound is, when it occurs, and where it is coming from. Existing works address these questions through separate tasks, such as sound source localization, diarization, sound event detection, and captioning, leading to specialized models and disconnected outputs. We instead unify these into one task called dense audio-visual grounding and train a single model, SoundingBoxes, that jointly captions, timestamps, transcribes, and localizes every sound event. To train our model, we develop an annotation pipeline that cascades specialized and reasoning models to generate labels at scale. On a new benchmark that evaluates all three jointly, SoundingBoxes nearly doubles the accuracy of Gemini 3.1 Pro. It also achieves the state of the art on sound source localization and speaker attribution, while remaining competitive on timestamping and captioning.

---


### 221. [VITRO: Extracting Objects Sealed in Refractive Containers with Gaussian Ray Tracing](https://arxiv.org/abs/2612.17345)

**<font color=#1a73e8>作者：</font>** Li-Zhong Szu-Tu, Ting-Lin Wu, Chia-Jui Chang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Museum specimens sealed in jars of preserving fluid or embedded in resin can only be photographed through their containers, where straight-ray methods bake the refraction into the object. Implicit methods trace refracted rays through a closed container but render at less than one frame per second, while fast Gaussian methods handle only one open water surface or thin glass that does not bend light. We present VITRO, a Gaussian ray tracing method that refracts each ray through a closed container and confines a medium to its interior. With the container, medium, and object kept separate, the object renders alone at 394 FPS, over 4,000x faster than implicit methods. In real captures, however, occluders and reflections leave some directions poorly observed, wrapping the extracted object in a semi-transparent haze that the medium hides until the container is removed. We suppress this haze by adapting two priors to refracted rays: a Refracted Visual Hull (RVH) that marks empty space during training, and a Referenced Iterative Dataset Update (Ref-IDU) that repairs object-only renders with a diffusion model guided by the distorted photographs. On seven objects captured in water-filled containers with pseudo ground truth, VITRO halves the Chamfer distance of the best implicit, Gaussian, or coding-agent baseline (1.96 vs. 3.86 mm). On real specimens, including three jars we imaged, adding RVH and Ref-IDU reduces haze magnitude by about two-thirds, particularly in novel views. Project page: this https URL

---


### 222. [Code as Pixels: Language Model Programs for Better Image Diffusion](https://arxiv.org/abs/2612.17346)

**<font color=#1a73e8>作者：</font>** Hongyang Du, Yunfei Xie, Cheng Wan 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Traditional computer graphics separates building a scene's layout and geometry from rendering it into pixels. By contrast, diffusion and flow-matching models dominate image generation and editing, yet struggle with text, layout, and structure. Natural language prompts cannot specify exact glyphs, counts, or spatial coordinates. Prior work steers generation in latent space via inversion, velocity editing, or attention manipulation, yet entangled latent representations remain hard to control. We argue that precise control belongs instead in explicit pixel space, and introduce Code as Pixels, a training-free framework that guides image diffusion with language model programs. At an intermediate step, we decode the one-step clean latent estimate for a coding agent to inspect and edit pixels, then re-encode and denoise only the modified region. In single-round text-to-image generation, Code as Pixels sets open-source state of the art on six of seven benchmarks, surpassing Qwen-Image and Nano-Banana-Pro overall. Within three refinement rounds, it enables frozen text-to-image models to perform single-turn and drift-free multi-turn editing without fine-tuning, surpassing Nano-Banana-2 and GPT-Image-2. Scaling test-time compute further lifts frozen MiniMax-H3-Image past proprietary Nano-Banana-3. Code as Pixels thus pairs deterministic code for precise control with diffusion for realistic generation and editing.

---


### 223. [MI-MMSearch: Multi-Image Vision Centric Benchmark for Multimodal Agentic Search](https://arxiv.org/abs/2612.17347)

**<font color=#1a73e8>作者：</font>** Kartik Narayan, Tian Cao, Zhen Yang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multimodal large language models (MLLMs) are now capable of leveraging external search tools for visual question answering. However, existing multimodal deep research systems still exhibit shallow multimodal reasoning. Current benchmarks typically rely on a single image, after which retrieval and reasoning proceed largely in the textual domain. Likewise, most data generation pipelines remain text-centric, using images primarily as retrieval cues rather than integral components of reasoning. This setup fails to capture challenges such as cross-image evidence aggregation, visual disambiguation, and reasoning over distributed visual context. To quantify these limitations, we introduce MI-MMSearch, a benchmark of 339 questions spanning 1-image, 2-image, and 3-image settings. Our tasks require joint reasoning over interconnected visual and textual evidence distributed across multiple images and external knowledge sources, preventing reliance on single-image or text-only shortcuts. The evaluations of state-of-the-art multimodal search agents on our benchmark reveals significant performance degradation as image cardinality increases, exposing failures in cross-image grounding, planning, and multimodal tool use. These findings highlight the need for deeper integration of visual evidence in future MLLM-based research agents.

---


## ⚠️ 待复核论文

> 以下论文保留内部待复核标记，并统一放在大模型章节末尾。

### 224. [When Do Two Hops Suffice?Learning Reusable Composition in Looped Transformers](https://arxiv.org/abs/2612.15632)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Ru Wang, Gouki Minegishi, Yivan Zhang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Systematic reasoning requires chaining learned atomic operations far beyond the depths seen in training. Weight-shared looped Transformers offer a natural substrate by applying one shared block per step, yet under shallow ($\le 2$-hop) supervision they collapse immediately past the training horizon. Through causal interventions, we trace this collapse to a representation-interface failure rather than missing atomic competence: semantic decodability does not guarantee continuous composability. Even when single-step states decode to the right tokens, hidden representations drift across loops, corrupting not only newly written outputs but, crucially, unexecuted operations that must wait through preceding loops before their inputs arrive. Without routing gates, test-time discretization, or deeper labels, we train a standard full-causal looped Transformer from $\le 2$-hop answers by pairing shallow execution alignment with Waiting-State Consistency (Wait-CS), a label-free self-supervised objective on clean or noise-perturbed synthetic states that preserves and locally contracts waiting operations around an unconstrained execution frontier. Trained on $\le 2$-hop answers alone, the model extrapolates 1,024$\times$ beyond its training depth (99.92% accuracy at 2,048 hops, where chain-of-thought, deeper supervision, reinforcement learning, and prior recurrent objectives hit sharp depth walls) and transfers the same shallow recipe to non-bijective navigation and dynamic in-context lookup. Read-tolerance probes further reveal that generalizing and failing loops share essentially the same single-step read tolerance: deep composition turns on once waiting drift and write error fall below this threshold ($\rho < 1$) and saturates inside a locally contractive basin. Two hops thus suffice once a looped network learns to keep both waiting operations and written outputs readable across loops.

---


### 225. [Does machine learning on Raman spectra still need preprocessing? A benchmark from chemometrics to tabular foundation models](https://arxiv.org/abs/2612.15816)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Mario Koddenbrock, Christoph Lange, Erik Rodner  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Raman models now monitor bioreactors, identify bacteria, and screen body fluids for disease, and all of them depend on a preprocessing choice made before training. Most evidence for that choice comes from studies involving few datasets and models. Tabular foundation models (TFMs), which have only recently proven strong on tabular data, have also rarely been tested on Raman spectra. In a large-scale benchmark, we apply 26 preprocessing recipes, fixed sequences of steps such as smoothing, baseline correction, and normalization, to 15 models, from partial least squares (PLS) to TFMs, on 118 regression and classification tasks across 46 public datasets. We compare choosing a recipe in advance, one for all models or one per model family, with choosing it for each task by cross-validation on its training data. Our results show that the model affects the error more than the recipe: even with its recipe chosen per task, no other model beats the TFMs on raw spectra. Preprocessing gains most for the models that are weakest without it and least for the TFMs; in regression, recipes with standard normal variate (SNV) or scatter correction help most, whereas the second derivative often worsens model performance. Choosing per task by cross-validation gains most; a recipe chosen in advance is a cheaper default that also improves on no preprocessing, one per model family in regression and one for all models in classification. Predicting the recipe from dataset properties did not improve on the recipe per model family. Machine learning on Raman spectra therefore still benefits from preprocessing, but less than from the choice of model. The 26 recipes are available in an open-source Python package with a scikit-learn interface, together with all code, the scores of every configuration, and an interactive project page.

---


### 226. [Latent Attention Models: Self-Supervised Representation Learning for Geometry Foundation Models](https://arxiv.org/abs/2612.15965)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Zhengqing Wang, Samuel Li, Pujith Kachana 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We propose Latent Attention Models, a novel self-supervised learning method for geometry- and motion-focused representations disentangled from appearance in videos. Going beyond latent action models (LAMs), we represent dense scene dynamics using a spatiotemporal array of latent tokens that directly encode the cross-frame attention maps computed in standard LAMs, thereby capturing dense correspondences. To prevent appearance leakage, we introduce two key techniques: asymmetric latent spaces between inverse and forward dynamics models, and appearance-free KQ attention for structure-appearance disentanglement. Under controlled evaluation settings, our approach outperforms leading self-supervised methods on nearly all geometry and motion benchmarks. On Sintel Final, we achieve competitive optical flow accuracy against state-of-the-art UFM with 444x fewer labeled training pairs, while reducing error by 29% under matched supervision. For camera pose estimation, our approach outperforms all existing state-of-the-art methods, including VGGT-Omega, on out-of-distribution hand-mounted camera videos. Our results position Latent Attention Models as a potential new paradigm for self-supervised representation learning focused on geometry and motion.

---


### 227. [Video-CER: Annotation-Free Grounded Video Understanding via Counterfactual Evidence Rewards](https://arxiv.org/abs/2612.16076)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Yeyao Tao, Liaoyaqi Wang, Elias Stengel-Eskin 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video question answering models often answer correctly without revealing where in the video the answer is supported, making predictions hard to verify. Temporal grounding tries to address this, but training it typically relies on temporal annotations that are expensive, noisy, and hard to scale. We propose Video-CER (Video understanding with Counterfactual Evidence Rewards), a reinforcement learning framework that learns grounding from question-answer labels alone. During Group Relative Policy Optimization (GRPO) training, the policy cites temporal segments alongside its answer, and a frozen evidence scorer evaluates them with two counterfactual rewards. The sufficiency reward favors segments that alone support the answer, and the necessity reward favors segments whose removal weakens support for the answer. Across grounded VideoQA, temporal grounding, and general VideoQA benchmarks, Video-CER improves localization without any temporal supervision: over the base model, grounded answer accuracy improves by 7.6 points on NExT-GQA and 7.2 points on ReXTime.

---


### 228. [AudioMixdown: Specialize with Multi-Reward RL, Then Distill into One Video-to-Audio Generative Model](https://arxiv.org/abs/2612.16135)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Sichen Zhu, Leslie Famularo, Andrea Fanelli  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reinforcement learning (RL) with reward models improves pretrained image and video generative models, but a general-purpose video-to-audio (V2A) generative model must serve various audio domains that may disagree on what to reward. Some rewards apply to only one audio domain. A shared reward can be valued in opposite directions in different domains. Domains also need different amounts of RL training. We introduce AudioMixdown, a post-training recipe built on this observation and the final video-to-audio model it produces. We train one expert per audio domain from the same pretrained weights, each with diffusion RL on its own mix of general and domain-specific rewards, and keep a checkpoint at its own step. We then distill the domain experts into a single student model by routed on-policy distillation: the student generates its own samples and, at every sampler timestep, matches the velocity of the expert for each sample's domain. In our experiments, the distilled model preserves most of the experts' gains in their domains, resulting in a unified model that improves on the base model in every expert's audio domain. We apply the proposed recipe to AudioX for sound effects, instrument music, and background music video-to-audio generation, exploring an effective recipe to keep RL affordable on the 2.2B-parameter model. The resulting AudioMixdown model improves on its base model on almost every metric in each input mode, including metrics never used as rewards, and outperforms PrismAudio, the prior RL-trained video-to-audio model, on most evaluation metrics.

---


### 229. [Scaling laws are not universal for glucose foundation models](https://arxiv.org/abs/2612.16153)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Junjie Luo, Xuzhe Zhi, Rui Han 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Foundation model builders use scaling laws measured on training loss to plan data and compute. However, glucose foundation models learn from limited continuous glucose monitoring data, so we do not know whether scale improves their downstream tasks. Here we trained 364 models on 57.5 million glucose readings from 2,660 patients, varying size, new readings, epochs, stride and encoding (numbers or tokens), and tested forecasting and six downstream tasks. From 1 million to 1 billion parameters, we found a larger model rarely helped, but more new data often did. With ten times more new readings, number-reading models' forecast error fell 7.4% 5 minutes ahead but only 1.1% 2 hours ahead. For downstream prediction, new readings improved age-group prediction but barely changed next-day time-in-range prediction. Reusing readings through more epochs or a finer stride mostly helped less than new readings. Builders of glucose foundation models should test scale task by task.

---


### 230. [Retrieving Surgical Experience: Video Foundation Models for Similar-Case Robotic Surgical Assistance](https://arxiv.org/abs/2612.16177)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Edoardo Fazzari, Nicola Messina, Alberto Vignola 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video-to-video retrieval in robotic surgery is a challenging yet potentially valuable capability for surgical education, preoperative preparation, and intraoperative decision support. By retrieving relevant segments from previously recorded procedures, surgeons can access reference cases exhibiting similar operative phases, steps, or anatomical situations. However, retrieval from large-scale surgical video archives remains difficult. Existing medical retrieval systems have primarily focused on text-based queries over clinical reports or image-based queries over preoperative imaging, while video-based retrieval remains comparatively underexplored despite video being the primary source of visual information during minimally invasive and robotic procedures. In this work, we present a training-free framework for efficient robotic surgical video retrieval. Our approach leverages foundation video encoders to extract semantic representations of surgical clips and uses FAISS-based similarity search for efficient nearest-neighbor retrieval, enabling real-time querying without task-specific model training. The framework is integrated into \textbf{SurgiMatch}, a web-based platform that manages surgical videos and their associated feature representations and supports both offline video queries and live-stream-based retrieval. We evaluate the proposed approach on three datasets: two public surgical video datasets, Cholec80 and MultiByPass140, and a private dataset of robotic urological procedures acquired with the daVinci Single-Port system, including prostatectomy and nephrectomy cases. The results demonstrate that foundation video representations enable meaningful retrieval across different surgical procedures and datasets without task-specific training, highlighting the potential of the proposed framework as a generalizable and real-time solution for surgical video retrieval.

---


### 231. [Evaluating and Improving Emotion Alignment in Human-Centric Video Generation via Human Preferences](https://arxiv.org/abs/2612.16259)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Haoyuan Xia, Hui Li, Chunyu Li 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Despite advances in human-centric video generation, fine-grained alignment between facial expressions and textual emotions remains challenging. While RLHF offers a promising approach, existing video reward models primarily target general visual, motion, and text--video quality, leaving emotion-specific reward modeling and fine-grained human preference data limited. To bridge this gap, we introduce EmoPref-12K, a dataset comprising 6.3 k unique prompts and 12 k human-annotated video preference pairs spanning diverse emotion categories, intensities, and temporal dynamics. We further establish EmoPref-Bench for reward model evaluation and train EmoPref-RM on 12,632 comparisons from human annotations, emotion labels, and captions. On held-out, in-domain EmoPref-Bench pairs, EmoPref-RM achieves 80.9% overall accuracy, compared with 67.8% for the strongest baseline. We further post-train a video generator with DiffusionNFT using EmoPref-RM, VideoReward, and HPSv3. Both automated metrics and human evaluations favor the post-trained generator in emotion alignment and video quality, highlighting the value of emotion-specific preference supervision for evaluating and improving text--video emotion alignment. Unlike description-level emotion preferences, EmoPref-12K provides human pairwise preferences between candidate generated videos conditioned on a shared fine-grained emotion description; to our knowledge, it is the first dataset with this specific supervision. The dataset and code are availabel at this https URL.

---


### 232. [LingSante-3.1-flash: Pushing the Frontier of Medical Intelligence](https://arxiv.org/abs/2612.16318)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** LingSante Team  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> We introduce LingSante-3.1-flash, an open-weight mixture-of-experts model with 560B total parameters and 25B activated parameters per token, designed to strengthen medical reasoning and professional judgment while retaining general capabilities. We target healthcare workflows in which models must interpret evolving evidence, decide what to query, and act in the environment to deliver results. To support this setting, we use a multi-stage pipeline that progressively moves from knowledge acquisition to clinical decision execution: (1) pretraining on mixed medical and general corpora for a broad knowledge foundation, including a curated 2.4T-token medical corpus, (2) midtraining connects clinical evidence, diagnostic reasoning, and agent interaction through diagnostic paths, case reports, and tool-use trajectories, and (3) post-training turns medical reasoning, behavior alignment, and long-horizon interaction into verifiable tasks. LingSante-3.1-flash thus learns evidence-grounded judgment and state-dependent action rather than isolated capabilities. We then integrate capabilities from specialized reinforcement learning into a single model using multi-teacher on-policy distillation (MOPD), addressing both imbalances across tasks and conflicts in teacher supervision, and introduce exploratory MOPD (E-MOPD) to preserve valid student solutions that differ from teacher-preferred formulations. Across extensive evaluations, LingSante-3.1-flash shows strong performance on complex reasoning and agentic tasks in both medical and general domains. Model weights are available at this https URL.

---


### 233. [Label-Efficient Few-Shot Adaptation of Foundation Models](https://arxiv.org/abs/2612.16493)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Anastasiia Rozhyna, Gábor Márk Somfai, Henning Müller 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Few-shot adaptation of pretrained vision encoders for optical coherence tomography (OCT) classification remains under-researched, particularly when only a few labeled scans are available per disease class. Retinal foundation models provide reusable ophthalmic representations, yet it remains unclear whether low-label OCT classification is better addressed by updating model parameters or by exploiting the geometry of frozen feature spaces. In this work, we evaluate frozen representations of three retinal-domain foundation models (RETFound, VisionFM, UrFound) and two general-purpose vision encoders (ImageNet ViT-B and DINOv2). We compare four adaptation strategies: a nearest-centroid prototype classifier, a linear probe, a k-nearest-neighbour classifier, and last-block fine-tuning. All methods are evaluated on two OCT datasets, OCTDL and OCTID, across few-shot regimes of $k$ $ \in {1, 2, 4, 8, 16, 32, 64} $ scans per class over ten few-shot episodes per configuration. Averaged across the five encoder and consistently for each of them a nearest-centroid prototype classifier on frozen features is the most label-efficient adaptation strategy on both datasets, with the strongest results obtained using UrFound. These results show that, for few-shot OCT classification, the geometry of frozen pretrained representations is more useful than additional parameter optimization, and that prototype classification provides an accurate, computationally efficient and label-efficient alternative to fine-tuning.

---


### 234. [Sepia: A Public Framework for Evaluating Pathology Foundation Models on Immunohistochemistry](https://arxiv.org/abs/2612.16520)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Alexandre Filiot, Oskar Thaeter, Valentin Gaury 等 13 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Immunohistochemistry (IHC) provides essential information for diagnosis and treatment selection, yet pathology foundation models (FMs) are predominantly evaluated on haematoxylin and eosin (H&E) images in current public benchmarks. Their generalisation to IHC therefore remains largely unknown, especially on cellular and tissue-level tasks. We introduce Sepia, an open evaluation framework for FMs on IHC. It brings together 17 public datasets and 4 external test sets spanning 33 markers and 11 organ and tissue groups, organised into 22 evaluation columns across seven task families, from cell detection and segmentation to slide-level clinical endpoints. The framework provides standardised splits, training seeds and bootstrap confidence intervals. Additionally, we introduce a unique paired HER2 dataset for assessing cross-scanner robustness on IHC, evaluating both grading agreement and feature similarity between images scanned using two scanners (AT2 and GT450). We compare 22 FMs and find that the 7 highest-ranked models, and 7 of the 8 most robust, were pretrained on both H&E and IHC. A scanner change alone shifts predicted HER2 grades upward in 16 of 22 models and moves a median 8% of predictions across the HER2-0 vs. HER2-low boundary. Smaller (8-pixel) patches are associated with higher cell-level rankings (p = 0.013). Code, data resources and leaderboard are publicly available at this https URL

---


### 235. [Let the Weak Judge: Annotation-Free Process Rewards for Multimodal E-commerce Relevance](https://arxiv.org/abs/2612.16666)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Hongjie Zheng, Jiahao Chao, Zhiqiang Liu 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Outcome-only reinforcement learning can improve final-label accuracy without making discriminative multimodal reasoning evidence-grounded. In tasks with a small label space, GRPO can exploit lexical shortcuts and fabricate forced associations: rhetorically plausible links that reach a target label without a supporting cross-modal evidence chain. Process reward models (PRMs) address this problem in principle, but usually require costly step-level annotations and can mis-score policy traces outside their training distribution. We propose WISE-GRPO, an annotation-free process reward based on evidence recoverability. At each intermediate step, we mask the policy's upfront answer and ask an independent weak-model committee to continue from the reasoning prefix. The prefix is rewarded only when the evidence it contains lets the committee recover the ground-truth label. An answer-first policy and a think-first evaluator prevent answer leakage, while progressive weights emphasize the integrative decisions near the end of the task template. Across four e-commerce benchmarks and two multimodal backbones, WISE-GRPO achieves the best accuracy among the evaluated methods in all eight settings, improving over outcome-only GRPO by +1.5 to +4.8 accuracy points. Analyses show that the reward tracks evidence rather than surface form and reduces forced-association behavior, without step-level human annotation.

---


### 236. [When the Gain Is in the Ruler: Criteria, Sampling, and Models: Quantifying Measurement Sensitivity in Post-Training and Agent Evaluation](https://arxiv.org/abs/2612.16742)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Jiawei Xin, Minjie Chen  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> In industrial post-training, evaluation scores directly govern operational decisions: whether to collect data, revise a recipe, or deploy a checkpoint. We analyze four recurring measurement failure modes in a production multi-document audit agent and its post-training stack, where initial conclusions reversed once the evaluation instrument was audited. (1) Scoring-criterion artifacts: relaxing strictness from L0 to L3 on 213 tool-calling items raises base-model hits from 127 to 168 (+32.3%), against a 0-4 item method spread, and reorders top checkpoints. (2) Label-attribution artifacts: rebuilding attribution from per-call execution logs reverses which internal model ranks highest across 13 projects. (3) Observation-window sensitivity: in a 340-step GRPO run, an unadjusted linear reward trend gives t = +2.91 over the first 200 steps but t = +0.15 over the full trajectory. (4) Reference-label instability: revising the adjudication rubric flips 46.8% of 760 paired votes, 89.6% in one direction, and reverses majority alignment on contested items from 17.6% to 70.0%. On a matched 396-item subset, disagreement follows criterion (39.4%) >> sampling (13.1%) > model family (12.1%). Controlled fine-tuning shows the criterion is written into weights: two LoRA adapters differing only in the rubric version behind their supervision disagree on 74.8% of held-out items versus 4.6% for a seed change (exact McNemar p = 4.0e-28, c = 0). Models amplify the inherited majority-class prior by 1.10x-1.73x relative to held-out priors (1.03x-1.48x relative to training priors), decreasing monotonically with scale. Because production pipelines lack expert sign-offs (expert_signatures = 0), reported accuracies are agreement rates with an active ruler; we propose a three-layer reference architecture (programmatic facts, silver standard, multi-family agreement) to make evaluation sensitivity explicit.

---


### 237. [Delivering the Right to Be Forgotten under GDPR: The Promise and Limits of Machine Unlearning](https://arxiv.org/abs/2612.16801)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Ziyao Liu, Yu Jiang, Kwok-Yan Lam  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> The RTBF under GDPR, which allows individuals to have their personal data erased, poses significant challenges for AI models, especially LLMs, which can memorize training data in their parameters. Machine unlearning offers a promising way to address these challenges. We examine its practical limits and identify priorities for data protection.

---


### 238. [How much EEG is in an EEG foundation model? A first-principles measure of what pretraining learns](https://arxiv.org/abs/2612.16910)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Jeet Bandhu Lahiri, Siddharth Panwar  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Pretraining is what makes an EEG foundation model, yet nothing measures what it learns. Pretext losses say how well a model fills in masked signal. Benchmarks score the encoder together with fine-tuning, heads and datasets, and disagree. We define $\eta$, an ABX discriminability index computed on the frozen pretrained encoder with real EEG. Two independent windows of one patient in one state are compared with a third in which one clinical meaning is changed by a known amount in natural units: the background state, an interictal epileptiform discharge at its natural signal-to-noise ratio, or the discharge's location. We prove that $\eta$ is zero for maps blind to the change, unbiased, invariant to similarity transforms and driven to zero by noise. A random-initialisation twin of each model isolates what pretraining added. Under a frozen specification we scored 15 open foundation models and tested pre-registered predictions in held-out patients and three external datasets. $\eta$ was reliable across disjoint patients ($\rho=0.95$) and predicted how each embedding organises unedited EEG in held-out patients, across models and within architecture (six of six tests). Six of eight external predictions held after Holm correction, including eyes-open/closed geometry at a new centre (202 subjects, $\rho=0.84$), the effect of pretraining there ($\rho=0.90$), and seizure geometry in 48 patients from a third centre ($\rho=0.72$). Cross-subject nearest-neighbour accuracy was not predicted. Pretraining raised $\eta$ in 11 of 14 working models, almost entirely through background state. No model organised discharges beyond band-power level, and every standard embedding was blind to discharge location, mostly because it averages over channels. $\eta$ measures what pretraining has put into an EEG representation, without labels and in physiological units, and can be checked on every checkpoint.

---


### 239. [Time-Series Foundation Models for Pre-Season Yield Forecasting in Data-Sparse Sub-Saharan Africa](https://arxiv.org/abs/2612.16959)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Abdoul Aziz Bonkoungou, Abdoul Kader Kaboré, Jacques Klein 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Early warning of harvest failure is central to famine prevention, but the official subnational yield estimates that anchor food-security monitoring in Sub-Saharan Africa are short, irregular, and noisy, and the agencies that most need forecasts can least afford to build them. Time-series foundation models (TSFMs) promise forecasting without model fitting: a frozen pretrained checkpoint, run on a CPU. We present, to our knowledge, the first zero-shot evaluation of TSFMs on such data: 1,104 maize, sorghum, and millet yield series from 15 countries (HarvestStat-Africa), under a leakage-free rolling-origin protocol (4,152 one-step forecasts, 2019-2024) comparing ten checkpoints from four families against local, global, tabular, and climatological baselines. Three TSFM families lead every time-series baseline on typical error for every crop (relative MAE 0.658-0.664 vs. 0.679), a 2-3% margin that is suggestive rather than decisive and does not extend to RMSE, which ties or trails the best baseline (0.42 vs. 0.42 t/ha for maize, 0.35 vs. 0.34 for sorghum, 0.37 vs. 0.35 for millet). TabPFN on lag features matches them (0.664): the gain comes from pretrained priors, and the TSFM interface removes the feature pipeline. A lightly fine-tuned 48M checkpoint is the best history-only model (relative MAE 0.653, RMSE 0.38 t/ha), and among units that keep reporting, the 205M model best ranks bottom-quintile harvests (AUROC 0.742). The advantage holds only one year ahead; once within-season satellite covariates exist, TabPFN with them is best overall (0.632), while zero-shot covariate conditioning fails. For pre-season risk profiling, a frozen or lightly fine-tuned checkpoint is a defensible default for a small team.

---


### 240. [LoopExit: Prefill Early Exit with Cache Sharing for Looped Transformers](https://arxiv.org/abs/2612.17080)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Jiayu Qin, Shipeng Bai, You Wu 等 14 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Looped Transformers deepen computation without adding parameters by iterating a shared block of layers across $R$ rounds, yet running every prompt token through all $R$ rounds inflates time to first token while per-round KV caches limit multi-turn concurrency. Existing remedies either share KV without accelerating prefill or rely on two-stage causal encoder-decoder rewrites rather than the standard Prelude-Core-Coda structure of looped models. We introduce LoopExit, which cuts prefill compute and persistent KV nearly in half without rewriting the three-stage backbone or adding parameters, exiting prefill midway while keeping all $R$ rounds during decoding. During prefill, only the final $w$ prompt tokens enter the remaining Core rounds, attending jointly to each layer's shared midpoint KV and a local window of width $w$, while Coda pairs with Prelude layers in reverse order and processes only the final prompt position without storing a KV cache. Across 144M-770M eight-round dense models, LoopExit lowers decode perplexity by 1.1%-1.4% over standard loops and retrofits pretrained checkpoints within 2%-10% extra tokens. Under matched budgets, it occupies a balanced, lossless operating point relative to same-backbone KV-sharing and heterogeneous looped encoder-decoder baselines. On from-scratch 51B KDA and 69B MLA looped MoEs, LoopExit improves four-benchmark averages by +2.78 and +1.33 points over non-loop baselines while closely matching standard loops. Further analyses confirm that midpoint exit holds across recurrence depths and requires only a fixed-width local window at long contexts, while end-to-end GPU benchmarks deliver 1.92x-1.98x 128K TTFT speedups with near-parity decode and higher fixed-memory throughput.

---


### 241. [Understanding and Harnessing Latent Knowledge in Large Foundation Models](https://arxiv.org/abs/2612.17246)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Fei Shen, Linrui Xu, Chuancheng Shi 等 14 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Large foundation models (LFMs) acquire knowledge that they do not always express or use reliably. For example, rephrasing a question can disrupt factual recall, while a model can answer a visual question correctly without using the image. To study this gap, we define latent knowledge as learned information and regularities whose expression or use is limited under specified task and access conditions. We trace its formation and organization, relate it to parametric and implicit knowledge and to dark knowledge in distillation, and compare studies by content, internal carrier, method, and supporting evidence. Behavioral comparisons reveal when answers change, but attributing a change to knowledge access requires accounting for the evidence each condition provides. Probes can recover information absent from an answer, while targeted interventions on components and computational paths test whether the model uses it to reach a decision. When performance improves, we must also ask where the information comes from. A prompt may cue prior knowledge, a supervised readout may learn part of the task, and a donor model may supply an item-specific clue. We therefore assess reuse by asking how recipients perform on new inputs, whether they still need the donor at inference, and which original capabilities they retain. We also review how studies measure accessibility and stability, use internal signals to assess answer reliability and model capabilities, and weigh gains against computational costs. Open questions include how to validate perceptual and action knowledge that is hard to verbalize, distinguish elicitation from new learning, and trace changes across architectures and updates. For scientific discovery, world models, and agents, the question is whether inferred regularities withstand independent tests, guide prediction and action in new settings, and can be revised in light of counterexamples.

---


### 242. [VOLT: 3D Medical Foundation Model for Volumetric Latent Tokenization](https://arxiv.org/abs/2612.17316)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Gayatri Deshmukh, Onkar Susladkar, Kiet A. Nguyen 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Medical foundation model (FM) development faces a critical trade-off between semantically aligned multimodal models constrained by paired data and scalable scan-only models with weaker clinical grounding, compounded by volumetric anisotropy and the scarcity of paired scan-text data. To bridge this gap, we introduce VOLT, a 3D medical FM for high-fidelity volumetric tokenization trained through a two-stage report-free pretraining strategy. Stage-1 learns robust through-plane priors through Depth Shuffle reconstruction and discretizes latents into compact codewords using the proposed Additive Binary Spherical Quantization (ABSQ) module. Stage-2 aligns these representations with clinical semantics through patch-consistency matching and distillation from a frozen vision-language teacher pretrained on scan-text pairs, without requiring paired reports for VOLT's own training scans. VOLT yields semantically structured representations that transfer effectively across segmentation, classification, visual question answering (VQA), report generation, and synthetic data generation. Compared with MedVAE, VOLT improves volumetric reconstruction PSNR by 4.19 dB. Under matched downstream protocols with frozen visual encoders, VOLT improves BTCV Dice by 6.30 points, reduces HD95 by 2.47, increases closed-ended VQA accuracy by 1.47 percentage points, and improves report-generation BLEU by 1.65 points.

---


> [!TIP]
> 当前位于：**201-242**（第 5/5 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | **201-242**

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
