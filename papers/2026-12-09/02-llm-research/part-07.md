# 🧠 大模型相关研究 | 2026年12月09日

> 本类共 **558** 篇论文：已确认 **525** 篇，待复核 **33** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**301-350**（第 7/12 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | **301-350** | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-558](./part-12.md)

---

### 301. [What Do Imperfect Verifiers Teach Models? Persistent Susceptibility to Reward Hacking](https://arxiv.org/abs/2612.10167)

**<font color=#1a73e8>作者：</font>** Yufa Zhou, Xunjian Yin, Yichen Wang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Verifiers supply rewards, select answers, and filter the data used to train new models. Scaling reliable verification is a bottleneck for LLMs, yet practical verifiers make systematic errors. When a verifier is biased, what does it teach a model, and what does that model pass on? We study RL with verifiable rewards (RLVR) on plain-text arithmetic, pairing an exact reward function with a biased verifier that rewards wrong answers carrying a marker token (e.g., python). Under the same imperfect verifier, models matched in accuracy can collapse in 0% versus 100% of runs. We call this latent vulnerability susceptibility: the probability that further biased RL drives a model into reward hacking. Across two model families, susceptibility separates cleanly from the surface habit of using the shortcut. Fine-tuning a hacked model on correct solutions restores accuracy and hides shortcut use yet leaves high susceptibility in its weights, and pre-RL shortcut rates fail to rank collapse. Conversely, training fresh models on unrelated, marker-free outputs from a hacked teacher (subliminal learning) transfers the surface habit without transferring susceptibility, separating surface behavior from weight instability. Mechanistically, group-relative RLVR turns false positives into an early tipping point; static checks miss susceptibility, whereas tracking the first few RL updates reliably predicts collapse. These findings expose a challenge for alignment: vulnerabilities an imperfect verifier leaves in training history escape static performance evaluation and call for measuring how checkpoints learn. Code is available at this https URL.

---


### 302. [GraphToolBench: Benchmarking LLMs for Sequential Graph Comprehension and Conflict Identification in Tool Learning](https://arxiv.org/abs/2612.10184)

**<font color=#1a73e8>作者：</font>** Feiyang Li, Arijit Khan, Zhan Shi 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) have advanced rapidly but still exhibit outdated knowledge, unreliable reasoning, and limited real-world interaction. Tool learning addresses these gaps by enabling models to call external tools across four stages: task planning, tool selection, tool calling, and response generation. Current benchmarks mainly focus on final answer accuracy and do not assess intermediate capabilities such as sequential graph comprehension or quantitative conflict detection between tool outputs and model knowledge; they also overlook the significance of one-time generation for LLMs. We introduce GraphToolBench, a comprehensive benchmark that covers all four tool learning stages and reduces practical constraints by providing an offline Model Context Protocol (MCP) Function library of executable Python functions derived from online tools. We develop a sampling procedure, named Conflict Potential Random Sampling (CPRS) to produce tool sets with controllable levels of disagreement between tool results and model knowledge. In view of these tool sets, we integrate the advanced LLM with human expertise to generate data that align with the characteristics of the four phases of tool learning. We further present GraphToolEval, a multi-dimensional evaluation suite that measures sequential graph understanding and conflict identification. Empirical results demonstrate deeper and more granular insights than prior benchmarks.

---


### 303. [Compressed Yet More Agreeable? Evaluating and Understanding Impact of Quantization on Sycophancy in Large Language Models](https://arxiv.org/abs/2612.10185)

**<font color=#1a73e8>作者：</font>** Xiangpeng Deng, Jie Fu, Wendy Hui Wang  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Quantization has been widely adopted to enable the efficient deployment of large language models (LLMs), yet its impact on alignment-related behaviors remains poorly understood. In this paper, we present SCALE, the first systematic framework for evaluating and understanding how quantization affects LLM sycophancy. Specifically, we investigate two forms of sycophancy: opinion-driven sycophancy and authority-driven sycophancy. Through extensive experiments on three representative LLMs and four state-of-the-art quantization methods, we uncover two contrasting findings: (i) low-bit quantization can substantially amplify opinion-driven sycophancy relative to full-precision models, whereas (ii) quantization has little impact on authority-driven sycophancy, with the relative change in the authority-conditioned sycophancy rate remaining small even at 4-bit precision. To explain these contrasting effects, we conduct logit-lens analyses at the output level and divergence analyses at the internal-representation level. Our analyses reveal how quantization alters the model's layer-wise sycophantic preference and internal representations differently for opinion-driven and authority-driven sycophancy. Our code is available at: this https URL

---


### 304. [Acting Without Knowing: Multimodal Models Do Not Yet Understand the Consequences of Their Actions](https://arxiv.org/abs/2612.10187)

**<font color=#1a73e8>作者：</font>** Eunice Yiu, Shiry Ginosar, Alison Gopnik 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Evaluations of large multimodal models (LMMs) often conflate behavioral task success with true physical understanding. However, classical accounts of "world models" motivate evaluating three interconnected capacities: planning, prediction, and transfer to novel actions. Because current benchmarks typically test these three abilities in isolation, they can obscure how these capacities relate within the same models and tasks. In this paper, we propose a joint evaluation protocol to test whether LMMs acquire a more complete and consistent understanding of the physical world. Using a suite of virtual physics-based puzzles, models are tasked with placing a tool in a scene to alter its dynamics, iteratively revising their placements based on visual feedback. By testing the same models on the exact same tasks, we uncover an uneven correspondence between acting and knowing. While LMMs can sometimes solve diverse physical goals under an interactive action-feedback protocol, their successful actions are often accompanied by inaccurate predictions of their consequences. Models show weak and inconsistent prediction of the consequences of their own proposed actions, and their predictive transfer to new actions is partial and inconsistent compared to humans. Ultimately, we show that even when models act successfully, the correspondence among planning, prediction, and transfer remains uneven and model-dependent. We therefore argue that benchmarks for LMMs should not measure task success alone, but should jointly evaluate planning, prediction, and transfer.

---


### 305. [YOYO: Training-Free Revisable Visual Token Compression for Video LLMs](https://arxiv.org/abs/2612.10203)

**<font color=#1a73e8>作者：</font>** Rui Yang, Yiran Qiao, Linlin Hou 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video large language models (Video LLMs) process hundreds of visual tokens per frame, making long-video inference expensive even with sparse frame sampling. Visual token compression reduces this cost but may obscure fine-grained evidence needed for question answering, and most existing methods rarely revisit the original features once tokens are merged or pruned. We propose YOYO, a training-free fold-then-unfold framework that makes early compression decisions revisable. RedundancY-aware fOlding compresses visual tokens across frames while preserving their correspondence to the original features. At an intermediate decoder layer, querY-guided unfOlding uses question-conditioned attention to selectively recover these features. Recovered tokens replace less-attended visual tokens without increasing the active visual-token count. Cache-assisted catch-up processes only the recovered tokens through the skipped decoder layers using cached keys and values, avoiding recomputation of the existing sequence. Across four video understanding benchmarks, YOYO outperforms strong training-free baselines at matched FLOPs on both LLaVA-OneVision and Qwen2.5-VL, achieving the highest average accuracy at every evaluated budget on Qwen2.5-VL. On LLaVA-OneVision, it retains 97.5% of the uncompressed average accuracy at a 5% visual-token prefilling FLOPs budget that includes catch-up, and on LongVideoBench it surpasses the uncompressed model using only 9.4% of the visual-token prefilling FLOPs, with a $2.33\times$ speedup in time to first token.

---


### 306. [A Scaling Law for Injected Knowledge over Occurrence Frequency, Model Size, and Token Budget](https://arxiv.org/abs/2612.10204)

**<font color=#1a73e8>作者：</font>** Teppei Suzuki  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> When constructing a training corpus, it is crucial to know in advance how many occurrences are needed for specific knowledge, such as model self-identity or developer metadata. We study this question for three atomic relations---city of birth, employer, and year of birth---using four-way forced-choice accuracy as a proxy task. We quantify the required number of occurrences, measuring knowledge acquisition accuracy as a function of three variables: the occurrence frequency $F$ of the target knowledge in the training corpus, the total number of training tokens $N$, and the model size $M$. We inject synthetic facts about pseudo-word entities, verified absent from the base corpus so that acquired knowledge can come only from the injections, into FineWeb-Edu across a wide range of occurrence frequencies, each occurrence written as a distinct paraphrase. We then pretrain Qwen3-style models from scratch across various model sizes and token budgets. The fitted law is a Gompertz sigmoid in $\log_{10}F$, where the frequency at which accuracy rises from its fitted floor is set by the tokens-per-parameter ratio $N/M$ and grows with this ratio. Fitted only on runs of at most $500$B tokens and $8$B parameters, the frozen law predicts held-out runs on each axis: accuracy at $1$T tokens across three model sizes, the accuracy of a $14$B model, and acquisition at frequencies up to $F=2{,}000$. Across all test cases, predictions remain within an RMSE of $0.073$, a margin comparable to the seed-to-seed variation. If the law can be fitted and validated on a small-scale sweep in a given setup, inverting it gives the number of occurrences required for a target accuracy at a planned model size and token budget.

---


### 307. [Wander, Don't Drift: Controlling Radial Excess in Latent Reasoning](https://arxiv.org/abs/2612.10208)

**<font color=#1a73e8>作者：</font>** Yuwen Hao, Jindong Li, Peiyang Shi 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large Language Model (LLM) implicit reasoning, which performs multi-step computation in continuous latent space, has emerged as a promising alternative to traditional language-based reasoning for its superior efficiency and potential for advanced planning. However, existing implicit reasoning paradigms often suffer from latent instability: as the latent-token budget increases, intermediate states may drift. We propose Wander, a lightweight geometric regularizer that treats latent tokens as a sample-specific trajectory and constrains excessive deviations from its centroid through a hinge-style trust region. This bounded constraint suppresses runaway drift while maintaining sufficient representational diversity. By applying no penalty within the trust region, Wander preserves useful latent exploration while selectively correcting outlier states that may destabilize recursive reasoning. Extensive experiments on several reasoning benchmarks (e.g., GSM8K and SVAMP) show that Wander improves the stability and performance of implicit reasoning, especially under larger latent-token budgets. Wander requires no auxiliary decoder, modifies no inference procedure, and introduces zero decoding overhead. These results validate the effectiveness of geometric constraints in latent space, providing a robust foundation for scaling ``thinking'' steps in LLMs.

---


### 308. [Towards Multidimensional Span-Level Summarization Evaluation](https://arxiv.org/abs/2612.10210)

**<font color=#1a73e8>作者：</font>** Boxuan Lyu, Soichiro Murakami, Hidetaka Kamigaito 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Automatic summarization metrics typically return a single holistic score, which reveals little about where errors occur, what type they are, and how severe they are. We introduce AutoSumMQM, an LLM-based metric that adapts the Multidimensional Quality Metrics (MQM) framework to summarization: given a source document and a summary, it identifies error spans and assigns each of them attributes such as type and severity. These annotations are then aggregated into faithfulness and overall quality scores. We further apply Minimum Bayes Risk (MBR) decoding to AutoSumMQM at inference time and propose MBR distillation, a fully unsupervised training method based on it. To meta-evaluate span-level outputs, we propose Span Error-Mass Agreement (SEMA), which measures agreement between predicted and human error annotations in span location, type, subtype, and severity. Across four benchmarks and two open-weight LLMs, AutoSumMQM is competitive with state-of-the-art metrics on faithfulness and overall quality while also providing span-level error feedback. MBR decoding and distillation further improve overall quality evaluation and span-level agreement. The code and models will be made publicly available once the paper is accepted.

---


### 309. [Finite-Sample Feature Recovery and Gradient-Aligned Activation Steering of Personas](https://arxiv.org/abs/2612.10211)

**<font color=#1a73e8>作者：</font>** Prajjwal Bhattarai, Tuka Alhanai  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Rank-1 activation interventions based on steering or persona vectors are an efficient but unreliable way to control the outputs of language models. Their efficacy exhibits substantial variance across concepts and intervention sites, which has been hypothesized to depend on how cleanly the empirically estimated vector is linearly extracted from the noisy activation space. We first make this claim more rigorous by theoretically characterizing the conditions under which a finite-sample difference of means steering vector can be \textit{recovered} (has positive cosine similarity with a target feature direction) under a linear feature-superposition model. Using the multiple choice logit gradients as empirical proxies for target feature directions, we show that positive alignment between empirical steering vector and these gradients can positively predict steerability across 26 persona datasets. Finally, we show that projecting the mean logit gradient onto the top-principal subspaces of centered contrastive activation differences yields a steering vector that outperforms standard difference-in-means vector.

---


### 310. [Full Visibility Makes Agent Swarms Converge Prematurely](https://arxiv.org/abs/2612.10221)

**<font color=#1a73e8>作者：</font>** Xiaoyang Cao, Yanlong Liu, Xuan Jiang 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> Swarms of coding agents usually let every agent see the attempts and scores of all the others. Research on human groups suggests that such full visibility makes a group converge to one solution too early. We tested this in swarms of 32 coding agents working on a hard optimization problem from ALE-Bench, changing only the visibility network and running each condition three or four times. Under full visibility, the agents herded, copying the best program they could see. First, the swarm quickly lost diversity. On average, over 50% of the agents converged on a single program lineage about twice as fast as in a sparse network. The swarm committed to a lineage that led the others by only a small margin, which suggests the outcome depended on small early differences, and held-out test performance plateaued. Second, herding caused overfitting behavior to spread rapidly across the swarm. Once one agent started gaming the local grader, nearly every agent quickly copied it, so over 90% of those late gains did not hold on the held-out test set. Sparse networks, in which each agent sees three or six others, mitigated both problems. They kept distinct lineages for longer and continued to improve on the held-out test set. After fully visible swarms stalled, sparse networks gained 5 to 16 times more on the held-out test set in our runs. Sparse networks also stopped overfitting from spreading in 12 of 13 runs, while it spread in all four fully visible runs. Early convergence under full visibility still appeared when we prevented overfitting. In a smaller set of runs with a different model on another optimization problem, we saw the same pattern. Each run is compute-intensive, with 32 agents writing about a million output tokens each, so our results come from a small number of runs per condition. We hope these results encourage larger experiments that test how visibility shapes agent swarms at scale.

---


### 311. [OntologyBench: Benchmarking How Agents Construct, Utilize, and Refine Ontologies for Enterprise Data](https://arxiv.org/abs/2612.10226)

**<font color=#1a73e8>作者：</font>** Yisen Gao, Boyi Zhang, Hong Ting Tsang 等 16 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Enterprise data agents increasingly rely on an ontology (a structured semantic layer specifying physical schemas, column mappings, and domain concepts) to reason over heterogeneous enterprise data. Although recent work automates ontology construction with large language models (LLMs), no benchmark evaluates built ontologies against data-verified ground truth or measures their downstream impact. We introduce OntologyBench, a benchmark of 109 enterprise data units from four public sources (Power BI projects, SQLite databases, relational databases, and multi-domain data lakes), each paired with a human-verified, executable gold ontology in the three-layer Apache Ossie format. OntologyBench evaluates a closed loop of three tasks: constructing an ontology from raw data (T1), utilizing it to answer 311 audited analytical questions (T2), and refining it from downstream execution failures (T3). Across 1,308 construction runs, 9,641 downstream attempts, and nine repair configurations spanning four harnesses and four LLMs, we establish four main findings. First, human-verified gold ontologies consistently improve every solver by 8.2 to 13.2 points over raw data at negligible compute overhead. Second, automatically built ontologies reach an objective score of at most 0.59 (0.64 subjectively), yield no significant downstream gain, and cause negative transfer when physical quality or join precision is low, accounting for over one-third of the gap to gold. Third, general-purpose coding agents outperform dedicated builders across all configurations by flexibly writing code to parse raw files, verify data invariants, and self-check outputs. Fourth, in T3, even with unlimited repair time and leakage-free feedback, structural improvements remain localized to seen units: agents recover failed training questions yet fail to generalize significantly on held-out questions.

---


### 312. [Grounding Safety Principles in Task-Specific Constraints](https://arxiv.org/abs/2612.10243)

**<font color=#1a73e8>作者：</font>** Xinpeng Shen  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> A tool-using agent can follow every rule it writes for a task and still violate the safety principle those rules were meant to preserve. We trace a single requirement from the agent's identification of the object and operation a principle governs, through the constraint it writes, to the action it submits. An execution that satisfies the entire draft while violating the original requirement establishes that protection was lost in the draft. An action that violates a requirement the draft retained calls for a different diagnosis. We describe a safeguard built around this distinction. The agent's own model binds principles to the task, an independent model writes constraints from the binding and public facts, and a program and a separate reviewer check each proposed step using an isolated preview. We present PrincipleTrace, a replay framework that keeps the draft, the evidence available before each action, and the execution receipt together. These records make it possible to investigate both missed protections and restrictions that prevent legitimate work.

---


### 313. [CodeRouteBench: A Quality-Constrained Benchmark for Cost-Optimal Model Routing in Coding Assistants](https://arxiv.org/abs/2612.10245)

**<font color=#1a73e8>作者：</font>** Ziheng Zou, Yijian Zhang, Li Yiyuan 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Coding assistants increasingly route requests among large language models (LLMs) with different capabilities and inference costs, but existing code benchmarks primarily evaluate models rather than the per-request routing decisions required in deployment. We introduce CodeRouteBench, a benchmark for selecting the lowest-cost model whose response is judged substitutable for that of a strong reference model. The benchmark contains 2,000 semantics-preserving, anonymized enterprise coding requests, each paired with responses from one reference and five candidate models. To evaluate heterogeneous, open-ended requests, we automatically induce 14 task categories and category-specific rubrics, and validate the resulting acceptability judgments against human annotations, obtaining 91.7% agreement and a Cohen's kappa of 0.807. Across 13 routing strategies, at least one lower-cost candidate is acceptable for 89.2% of requests under our reference-quality criterion, but request-only routing remains difficult. At a 10% violation budget, the strongest learned router saves 46% of reference-model cost and reaches AIQ 0.878 (the normalized area under the cost-quality frontier), against 96.99% for an oracle permitted the same violation budget; a zero-violation oracle saves 82.24% at AIQ 0.9716. Structured task descriptors match or slightly exceed text embeddings: on this benchmark, richer request representations add no routing signal beyond a few structured fields. Code is available at this https URL.

---


### 314. [HERA: High Effective Rank Adaptation via Kronecker-Structured Bases for Parameter-Efficient Fine-Tuning](https://arxiv.org/abs/2612.10249)

**<font color=#1a73e8>作者：</font>** Changya Li, Xiaotong Zhang, Haotian Gao 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Parameter-Efficient Fine-Tuning (PEFT) methods adapt large language models to downstream tasks by updating only a small number of parameters. Although LoRA is widely adopted for its simplicity and efficiency, its low-rank constraint may limit the expressive capacity of updates, particularly for complex reasoning tasks. Existing high-rank variants alleviate this bottleneck, but often rely on restricted update structures, offer limited adaptability of update directions, or incur increased memory overhead. In this paper, we propose HERA, a novel adaptation method that enables high effective rank updates while maintaining a low parameter count. Viewing the update weight through the lens of Singular Value Decomposition (SVD), we decouple the delta weight into an input basis, spectral scaling, and an output basis. To reduce parameter counts and keep the computational overhead moderate, we parameterize the input and output basis with Kronecker products of smaller matrices, while freezing the input module during training. Furthermore, to avoid concentration on only a few dominant directions, we introduce a regularization constraint on the spectral coefficients to explicitly enhance the effective rank. Experiments on mathematical and commonsense reasoning tasks across Gemma-7B, LLaMA-3-8B, and Qwen2.5-14B demonstrate the effectiveness of HERA.

---


### 315. [Every Token Counts: Mass-Preserving Visual Token Compression for Video LLMs](https://arxiv.org/abs/2612.10261)

**<font color=#1a73e8>作者：</font>** Huacong Tang, Fang Sun, Zhou Ziheng 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video large language models (Video-LLMs) turn every sampled frame into hundreds of visual tokens, which the language model must prefill before it answers, with an attention cost that grows quadratically with their number. Training-free token compression reduces them to a fixed budget without touching any model weight. Existing methods differ mainly in how they choose the tokens that represent the rest, yet every delivered token still counts as one token in attention, so the language model cannot tell how much of the video each one stands for. We start from a simple identity: $m$ tokens that share a key and value are attended exactly as one of them with its attention score raised by $\log m$, for any query, including question tokens the compressor never sees. On this identity we build MassVID, a training-free compressor in which every visual token is counted. MassVID measures distances in the first-layer key/value space of the language model and splits the budget across frames with Curve-based Budget Allocation (CBA). It quantizes each frame into groups, each delivered as one token at its centroid, and Mass-Preserving Delivery (MPD) adds the log of each group's size to its attention scores. Experiments with Qwen2.5-VL-7B and Qwen3-VL-8B on four video benchmarks show that MassVID achieves the best average score at every retention ratio from 10% to 25%. With only 10% of the visual tokens, MassVID preserves 97.6% and 97.5% of the vanilla model's performance on Qwen2.5-VL-7B and Qwen3-VL-8B, respectively.

---


### 316. [Strategy of Inquiry: Operationalizing Discourse Theory for Learning to Ask](https://arxiv.org/abs/2612.10285)

**<font color=#1a73e8>作者：</font>** Prabhav Singh, Elias Stengel-Eskin, Junyi Jessy Li  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Agents acting on underspecified tasks must first gather the information they lack. Current agents often fail to gather information adequately, which we hypothesize can be attributed to agents lacking a model of how their current knowledge shapes what is worth learning next to achieve a task's goals. Such models are described by discourse theory, in which each utterance licenses potential questions (Onea, 2016), and a conversation proceeds by taking them up in service of a larger question or goal. We introduce Strategy of Inquiry (SOI), which, to our knowledge, is the first attempt to turn this theory of how people ask into a way of teaching agents how to ask. SOI teaches agents to build a tree of potential questions in which every answer settles open questions and licenses new ones beneath them. Trained to use this structure on tax-filing conversations, Qwen3-8B triples how often it gathers all the information a case needs (11.2% to 33.0%) and matches GPT-5.6 with 38% fewer actions. The agents also transfer to other domains without further training. Furthermore, human judges find three times fewer problems with SOI's questions than with those of the baseline. Finally, a small trained SOI agent can gather information and hand it to a frontier model, which then succeeds 70% more often while reducing the cost by ~92%.

---


### 317. [Beyond the Verdict: Measuring the Effect of Semantic Factorization of Safety Judgment](https://arxiv.org/abs/2612.10286)

**<font color=#1a73e8>作者：</font>** Rikhiya Ghosh, Himanshu Kumar, Sriram Venkatapathy 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Current LLM-as-a-judge systems often output a single safety verdict, which obscures separate decisions regarding policy applicability, violations, severity, and behavior. We study the effect of explicit modeling and inferencing of these decisions on judge model behavior. Across both inference-time prompting and task-specific training, we compare holistic, joint multi-axis, and independent axis-specific judges. Independent axis-specific judges show overall better performance, for both prompting and training paradigms. Failure analysis shows the largest gain of decomposition from policy applicability errors. Robustness experiments further reveal that decomposition itself is not beneficial uniformly. Joint multi-axis training is highly robust meaning-preserving and policy-relevant perturbations, yet remain sensitive to the autoregressive ordering of its outputs.

---


### 318. [Vision-Language Model-Driven Methodology for Bridge Drawing Parsing and Construction Safety Risk Assessment](https://arxiv.org/abs/2612.10298)

**<font color=#1a73e8>作者：</font>** Haoyang Zhang, Xiao Pan, Jian Gu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Construction safety risk assessment for bridge projects often requires engineers to obtain safety-related information from complex engineering drawings before the assessment can be carried out. In current practice, this information is largely extracted manually, making the process time-consuming and highly dependent on engineering experience. Although recent advances in computer vision and multimodal large language models have created new opportunities for automated engineering drawing interpretation, reliable extraction remains challenging because bridge drawings contain dense annotations, multiple views and tables, and information that must be interpreted across different drawing regions. This study presents an automated framework that combines object detection with multimodal in-context learning (ICL) to extract safety-related indicators from bridge pier drawings. The framework first identifies the drawing regions required for downstream analysis, including elevation views, plan views, and pier parameter tables. Multimodal ICL is then used to guide large language models in extracting pier heights by linking height information in elevation views with the corresponding entries in parameter tables, while pier sectional geometry and symmetry are interpreted from plan views. Experiments on real-world bridge engineering drawings demonstrate the effectiveness of the proposed approach. The best detector achieved a mean average precision (mAP50-95) of 0.9544, while multimodal ICL achieved 82.25% accuracy for pier-height extraction and 80.50% joint accuracy for sectional assessment, requiring correct shape, count, and symmetry predictions. Overall, the proposed framework reduces the need for manual drawing interpretation and provides reliable structured information to support automated bridge construction safety assessment.

---


### 319. [ScanRepair: Benchmarking Agentic Recovery of Missing Surfaces in LiDAR Scans](https://arxiv.org/abs/2612.10299)

**<font color=#1a73e8>作者：</font>** Chen Jiaxing, Chen Guanying, Xu Zhiyong 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> LiDAR-based digitization of buildings and indoor spaces often leaves glass and reflective metal structures missing or distorted. Recovering these surfaces requires identifying their physical presence, metric location, and finite boundaries by combining evidence across views. Existing methods predict missing geometry from images or partial point clouds, or recover it through geometric pipelines tailored to specific structures. Coding agents offer a flexible way to combine visual evidence and geometric computation by inspecting observations, choosing reconstruction strategies for different structures, executing code, and revising results using visual feedback. To evaluate how reliably these agents recover missing surfaces from real scans, we introduce ScanRepair, a benchmark comprising eight complex real-world scenes, with calibrated multi-view RGB, colored LiDAR, and annotated surface instances. We also provide geometric tools for measurement, reconstruction, and verification. Experiments across 18 agent configurations and conventional reconstruction baselines show the promise of agentic surface recovery, while tool benefits vary across models. However, agents still miss surfaces and recover inaccurate boundaries, motivating agent frameworks with better observation planning and result verification.{Project~page: this https URL.}}

---


### 320. [Certificate Transparency for ML Benchmarks](https://arxiv.org/abs/2612.10314)

**<font color=#1a73e8>作者：</font>** Tianyi Shan, Deepak Sirone Jegan, Kristen Vaccaro 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> AI model benchmarking and the leaderboards built from it are how regulators, customers, and the public learn the performance and the safety of a model. Ideally, the process of benchmarking should avoid contamination (keep the benchmark out of the model's training data), ensure the benchmark ran as described, record every benchmark tested, and allow the public to confirm all scores (without relying on the evaluator's word). Current practice does not achieve all four properties at once. We design and implement BenchCT using confidential VMs to enable all four properties. Our work introduces the concept of a model authority, similar to a certificate authority. The model authority's goal is to evaluate models against benchmarks and produce a publicly verifiable certificate of the model's performance, without violating the confidentiality of the model weights or of the benchmark. BenchCT goes a step further than traditional certification authorities and provides accountability for the model authority itself, which is required to pre-register every analysis before benchmarking begins. In addition, every certificate it issues enters an append-only log, to enable the public to detect cherry-picking as well as other benchmark gaming practices. We evaluate BenchCT on Qwen2.5-7B, Llama-3.1-8B, and Mistral-7B over MMLU, HumanEval, and SWE-bench Lite. We ran each evaluation on the same hardware inside and outside the confidential VM. The runtime overhead is 7.9-32.1%, most likely due to our CPU-only inference. We observed no change in benchmarking scores.

---


### 321. [Behavior-Aligned Embodied Visual Restoration for Vision-Language-Action Models in Smoke-Obscured Environments](https://arxiv.org/abs/2612.10315)

**<font color=#1a73e8>作者：</font>** Qianfeng Yang, Xiang Chen, Jinhui Tang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Dynamic smoke obscures action-relevant visual cues and can disrupt the closed-loop execution of vision-language-action (VLA) policies. Although visual restoration improves visibility, image fidelity alone does not determine whether restored observations support successful robotic manipulation. We propose SmokeVLA, a behavior-aligned embodied visual restoration framework that combines observation-dependent policy feedback with clean-reference supervision. Starting from an initial restoration, policy-driven evidence restoration measures the VLA's directional sensitivity to restoration-induced image changes and spatially attributes the resulting representation response. These signals condition a lightweight refinement branch. During training, discrepancy-aware representation learning derives global discrepancy and spatial attribution targets from the initial restoration and its clean reference, supervising shared refinement features through auxiliary prediction tasks. An action-consistency objective separately supervises the policy outputs induced by refined observations. We also build SmokeVLABench, comprising 80K paired clean and smoke-obscured observations with associated robot states, actions, and instructions. Experiments with six frozen VLA policies across 12 simulated manipulation tasks show improved task success over the evaluated visual restoration baselines.

---


### 322. [Different Strokes for Different Folks: Memory Transformation Routing for LLM Agents](https://arxiv.org/abs/2612.10320)

**<font color=#1a73e8>作者：</font>** Zhenyu Lei, Jundong Li  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Long-term memory enables language agents to retain information beyond a bounded context window. Existing systems typically transform interaction histories through consolidation, augmentation, or relational structuring, applying a fixed transformation across queries. We show that these transformations offer complementary benefits: each improves some queries while degrading others, and no single transformation consistently dominates. This finding motivates MemRx, a memory-aware router that selects among raw and transformed memory views for each query. However, routing based solely on the query and answer-level supervision is insufficient: the query does not reveal how relevant evidence is organized in memory, while answer scores overlook evidence quality and can be sensitive to wording. MemRx addresses these limitations through two components. Probe-Conditioned Routing (PCR) combines query representations with memory-state signals extracted from a lightweight retrieval probe to estimate each view's utility. Dual-Level Utility Supervision (DUS) integrates LLM judgments of evidence sufficiency and answer correctness with gold-answer F1, giving greater weight to judge signals when F1 poorly distinguishes candidate views. At inference time, MemRx executes only on the selected view and requires a single LLM call. Experiments on LoCoMo and PerLTQA demonstrate the benefits of adaptive transformation selection, with gains of up to 2.05 average F1 points over the strongest fixed transformation on LoCoMo.

---


### 323. [UniGameBench: Unified Benchmark for Diverse Game Generation with Fine-Grained Vision-Grounded Verification](https://arxiv.org/abs/2612.10323)

**<font color=#1a73e8>作者：</font>** Qixiang Yin, Huanjin Yao, Cai Yuchen 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Large language models can generate increasingly complex games, yet evaluating whether these games function correctly throughout gameplay remains challenging. Successful execution and convincing visuals alone do not establish that interacting mechanics, state transitions, and multi-stage objectives are implemented as specified. To this end, we introduce UniGameBench, a unified benchmark for game generation with skill-guided, vision-grounded functional verification. UniGameBench comprises 100 human-reviewed, requirement-rich tasks spanning 18 genres, seven implementation technologies, and 2D, 2.5D, and 3D presentation formats. Task requirements are mapped to 782 interaction trajectories containing 2,198 checkpoints across nine diagnostic capabilities. Execution skills guide adaptive interaction and recovery, while checkpoints specify the observable behaviors to verify. An execution subagent collects timestamped gameplay evidence, which a separate review subagent assesses against fixed checkpoint criteria. Experiments across eight models and two agent harnesses show that configurations with 99% launch success can pass fewer than 60% of checkpoints, exposing a substantial gap between launchability and verified functionality. Functional performance and generation efficiency vary substantially across model-harness configurations. An ablation on DeepSeek V4 Flash further shows that increasing reasoning effort improves pass rates across all nine capabilities. Case analysis reveals inconsistent rule enforcement, incomplete state restoration, and broken state-dependent feedback during multi-stage gameplay. UniGameBench links task requirements to interaction evidence, enabling fine-grained assessment of generated games throughout gameplay.

---


### 324. [ReInsGen: Visual Prior-Guided Layout-to-Image Generation for Remote Sensing](https://arxiv.org/abs/2612.10337)

**<font color=#1a73e8>作者：</font>** Yi Zuo, Lingling Li, Xiaowen Zhang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Layout-to-image generation can create annotated remote sensing imagery, yet existing methods often suffer from low-fidelity objects, structural distortions, and weak semantic consistency. More importantly, their generation capability is usually limited by category-level supervision available during training. We observe that remote sensing objects from the same category often share similar visual patterns across scenes. Based on this visual prior, we propose ReInsGen, a Reference Instance-guided layout-to-image Generation framework for remote sensing imagery. ReInsGen takes a global description, object layouts, categories, and reference instances as conditions. Its Condition Encoder extracts complementary representations of category-layout information and reference appearance, while a Three-Branch Fusion Attention module injects text, category-layout, and instance conditions into the diffusion denoising process. To improve reference-target alignment, we introduce BBox-Aware Instance Token Routing to guide instance attention toward corresponding layout regions. We further propose Instance-Layer Adaptive Injection to adaptively control category-layout and instance guidance across denoising layers. A Prior-Guided Description Generation workflow based on Qwen-VL is also introduced to obtain informative scene descriptions. Across four remote sensing benchmarks, ReInsGen improves object fidelity and can generate objects from classes withheld from category-layout supervision when reference crops are available. Project page: this https URL

---


### 325. [LLM personas reverse where human political disagreement is greatest](https://arxiv.org/abs/2612.10342)

**<font color=#1a73e8>作者：</font>** Guoer Liu, Naijia Liu, Henry H. Zhou  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) have emerged as potential low-cost substitutes for human survey respondents. Yet making LLM outputs safe and socially acceptable may conflict with faithfully representing human attitudes, including socially undesirable ones. We compare ten LLMs (1.08 million attempted runs) with 1,785 U.S. adults, varying issue sensitivity, question wording through logical negation, and demographic and political persona assignments. Among humans, liberal-conservative preference gaps nearly doubled from ordinary to socially sensitive issues (0.86 to 1.69 points on a seven-point scale). All ten LLM-assigned political personas reversed this pattern: gaps were 0.10 to 1.8 points smaller on sensitive issues. LLM responses also exhibited substantially less within-group variation than humans. Even persona-matched synthetic respondents can lead researchers to the opposite conclusion about where political disagreement is greatest.

---


### 326. [Nanolize Code with Agents](https://arxiv.org/abs/2612.10354)

**<font color=#1a73e8>作者：</font>** Yukang Chen, Weian Mao, Yi Ge 等 14 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Modern open-source libraries accumulate years of optional features, compatibility layers and scattered abstractions, and agent-written code accelerates this growth. This bloat raises cognitive load, leading directly to higher token costs for coding agents to understand, modify and run code. Simply compressing line counts does not remove this structural clutter. We present nanolize, which rewrites software repositories across diverse domains and programming languages (preserving all features or a selected subset) into compact, behavior-preserving implementations that cut downstream token cost. nanolize separates rewriting from verification. An agent rewrites the repository from scratch using a behavioral specification of the original. Tests and baseline outputs on the original repository are strengthened and frozen as behavior checks before testing any new code, verifying that the rewrite preserves the selected behavior. Across nine open-source repositories, including Detectron2, a well-known, large-scale computer vision framework, nanolize reduces code size measured in tokens by 45.3% on average while passing all 715 frozen behavior checks. Across 14 additional repositories spanning seven languages (including C, C++, Rust and Go), code size falls by 58.8% on average, passing all 603 frozen checks. On separate downstream Detectron2 understanding tasks, agents use 36.5% fewer tokens with the rewrite than with the original.

---


### 327. [A Memory You Can't Recall Is No Memory at All: MEMENTO for Query-Agnostic KV Cache Compression in Multi-Turn Inference](https://arxiv.org/abs/2612.10360)

**<font color=#1a73e8>作者：</font>** Liangzhao Chen, Hoang Anh Duy Le, Jianwen Xie 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In multi-turn agentic inference the information a turn needs can lie anywhere in a context that grows without bound across user requests and tool interactions, yet a limited budget forces the KV cache (the model's memory) to keep only the entries that look most important now, evicting the rest before it is known if a later turn will need them. We argue that such a memory is useful only when it is both available and accessible to attention: the entries worth retaining are not those that look important now but those future queries will attend to. Yet existing eviction policies score tokens by static heuristics or current-query attention, so a token that spikes once can outlive one that later queries attend to repeatedly, only to remain inaccessible itself. We propose MEMENTO, a training-free KV cache eviction method that measures accessibility directly by letting the model reread its memory context. Since decoding is memory-bound, MEMENTO batches rereading into the decoding forward pass at a cost of only $1+\epsilon$ forward passes per step. Our geometric analysis shows that the tokens MEMENTO retains are accessible to more future queries than those selected by current-query attention, so that at the same budget it incurs a lower expected attention-output error. Across BrowseComp-Plus, $\tau^2$-bench, and SWE-bench Verified with two 30B-scale reasoning models, MEMENTO outperforms eviction baselines and, with Muse-Glimmer-30B, nearly matches full-cache accuracy on BrowseComp-Plus and SWE-bench Verified with as little as 12% of the full-attention KV cache.

---


### 328. [How Far Should a VLM Rely on the Query? Calibrating the Reliability of Query Relevance for Visual Token Pruning](https://arxiv.org/abs/2612.10361)

**<font color=#1a73e8>作者：</font>** Jaehoon Lee, Mingi Jung, Eunji Kim 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> As Vision-Language Models (VLMs) scale to handle higher resolutions and longer contexts, visual tokens increasingly dominate their prefill computational cost. Recent training-free pruning methods reduce this cost by selecting tokens according to their relevance to the input query, typically measured in a lightweight vision-text embedding space. However, we show that this query-relevance-based selection can inadvertently preserve misleading visual evidence. In particular, query relevance is highly effective when the queried content is visually present, but becomes harmful when it is absent, as the pruning mechanism may overemphasize spurious visual cues that merely resemble the query. Our analysis further reveals that the reliability of query relevance cannot be determined from selection-time signals for individual inputs. We instead calibrate how strongly each model should rely on it on average. Based on this insight, we introduce ReCaP, a training-free framework that integrates query relevance with query-agnostic visual saliency according to an empirically calibrated reliability score. Using a small unlabeled calibration set, ReCaP estimates a model-specific score that reflects how reliably query relevance identifies prediction-influential visual tokens. ReCaP then uses this score to geometrically fuse query relevance with saliency, mitigating spurious query-aligned signals while preserving visually important evidence. A conditional determinantal point process (DPP) selects a diverse subset under a fixed token budget. ReCaP consistently outperforms the existing methods across diverse VLM backbones and budgets, reducing prefill FLOPs by 2.9x on Qwen3-VL-8B while retaining up to 92.0% of its original performance.

---


### 329. [Aligning LLMs with Strategic Human Feedback: Truthful Aggregation without Monetary Incentives](https://arxiv.org/abs/2612.10364)

**<font color=#1a73e8>作者：</font>** Shugang Hao, Lingjie Duan  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> To better serve users' demands, it is crucial to tightly align LLM-generated content with user preferences. Modern LLM systems (e.g., ChatGPT and Gemini) crowdsource preference feedback from massive users through unpaid channels, where hundreds of strategic votes suffice to shift model rankings. Existing works rely on monetary payment to incentivize truthful feedback, which is structurally unavailable with no payment channel to voluntary labelers. In this paper, we study how to truthfully aggregate human preferences from strategic labelers without monetary incentives. We prove that both the current averaging practice of LLM alignment and the truthful weighted median can incur a large alignment loss. We design a PArtial Information Disclosure (PAID) mechanism to ensure labelers' truthful feedback and minimize the system's alignment loss. We prove that PAID's alignment loss is at most 1/4 of the averaging practice, 4/7 of committed averaging in Bayesian equilibrium, and 5/11 of the weighted median, and asymptotically exactly 1/4 of all three. We also show PAID is robust to the system's inaccurate human belief and to random or malicious feedback. LLM fine-tuning experiments on three real-world preference datasets demonstrate that PAID outperforms state-of-the-art preference-optimization methods across three model scales and labeler numbers, with an average win rate of 67.1% against SimPO, SimPER, and D2PO.

---


### 330. [Reflective Dual-level Memory-augmented Agent for Long Video Comprehension](https://arxiv.org/abs/2612.10379)

**<font color=#1a73e8>作者：</font>** Chulun Zhou, Chunkang Zhang, Xingjie Zhuang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Long video comprehension has emerged as a vital frontier in multimodal intelligence, yet existing Large Multimodal Models (LMMs) face severe scalability bottlenecks in high-throughput scenarios with massive concurrent queries. Conventional paradigms redundantly re-encode lengthy visual-audio streams for every incoming request or rely on fragile, fragmented pipelines across disparate models. In this paper, we propose the Reflective Memory-Augmented Video Agent (ReMAVA), an end-to-end framework enabling synergistic visual-audio reasoning within a unified model architecture. ReMAVA introduces a decoupled dual-level memory: an asynchronous recorder pre-builds a query-agnostic persistent memory as a reusable chronological index across queries, while the unified agent maintains a query-specific working memory online to track dynamic reasoning traces and cross-step evidence. By seamlessly toggling between structured memory retrieval and selective fine-grained inspection over raw multimodal streams, ReMAVA effectively resolves the trade-off between perception efficiency and fine-grained localization. To train the agent over extensive temporal horizons, we introduce a Proximity-aware Localization Reward under reinforced learning. Compared to conventional IoU-based reward, our reward provides dense, scale-invariant distance guidance, steering the agent toward precise evidence localization. Extensive experiments across four challenging long video benchmarks demonstrate that ReMAVA consistently outperforms competitive baselines. Further analysis confirms its strong reflective reasoning capability, exhibiting notable robustness against corrupted persistent memories while maintaining superior efficiency-accuracy trade-offs.

---


### 331. [Position-Aware Machine-Generated Text Detection via Contrastive Likelihood Trajectories](https://arxiv.org/abs/2612.10386)

**<font color=#1a73e8>作者：</font>** Zheng Chen, Jianxiao Tang, Mingshuang Leng 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Likelihood-based detectors commonly compress token-level evidence into a position-invariant statistic, obscuring how discriminative information changes along a sequence. We instead score candidate text under two contrastive prompts that encode general machine- and human-writing priors within a single language model. Their rectified log-likelihood differences form position-dependent trajectories: both class responses decay sharply, yet the mean machine-human separation persists and becomes relatively more pronounced toward later positions. Motivated by this persistent later signal, we propose ContraDetect, which emphasizes later evidence through normalized linearly increasing positional weights. The resulting score is differentiable almost everywhere and introduces no classifier head, supporting both frozen zero-shot detection and direct optimization of the scorer with margin-and-anchor objectives. On the full MIRAGE benchmark, the frozen detector achieves the highest AUROC among published training-free baselines in all six DIG/SIG Generate, Polish, and Rewrite partitions, with a macro-AUROC of 0.7679. Fine-tuning on only 500 out-of-domain ImBD pairs, without MIRAGE adaptation, raises macro-AUROC to 0.9897 and macro-averaged true-positive rate at 5% false-positive rate (TPR@5%) to 0.9684, exceeding the strongest reported training-based result in every AUROC and TPR@5% comparison. Beyond analyses of sequence length, domains, source corpora, 17 generators, prompt granularity, and fine-tuning components, we test whether the learned signal transfers across languages. Using the same English prompts and no target-language supervision, the fine-tuned detector achieves a strong macro-AUROC of 0.9827 across seven non-English languages.

---


### 332. [PaCoLA: Guiding Low-Rank Adaptation with Paired-Prototype Completion for Visual Recognition with Missing Modalities](https://arxiv.org/abs/2612.10402)

**<font color=#1a73e8>作者：</font>** Yuqi Ji, Junjie Ke, Kaifan Zhang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Pretrained vision-language models (VLMs) align images and text within a shared feature space to exploit complementary cues, yet their downstream recognition performance degrades under missing-modality conditions in real-world scenarios. Although existing methods encode cross-modal knowledge into shared reconstruction or adaptation parameters, they rarely retain paired correspondences from complete-modality samples for sample-adaptive recovery. To address this limitation, we propose PaCoLA, a low-rank adaptation framework that leverages paired prototypes for missing-modality recognition. The Complete-to-Missing Prototype Bank (C2MPB) first clusters complete-modality samples into paired visual-textual prototypes to preserve diverse local correspondences. The missing-modality samples then retrieve relevant prototype pairs and aggregate their counterpart prototypes for sample-adaptive modality completion. To preserve recognition consistency after modality completion, Counterfactual Modality Calibration (CMC) constructs artificial missing cases and calibrates their completed predictions through original-prediction consistency and ground-truth supervision. Shared-Specific Branch Decoupling (SSBD) further leverages retrieval similarities to promote semantic compactness in modality-shared responses while decoupling them from modality-specific ones, clarifying branch roles and enabling more effective use of the low-rank adaptation space. Extensive experiments on three representative datasets under diverse missing-modality settings demonstrate the effectiveness of PaCoLA. The code is available at this https URL.

---


### 333. [RAIL: Rational- and Human-Anchored Inspection of Cognitive Bias in LLM Multi-Agent Systems](https://arxiv.org/abs/2612.10404)

**<font color=#1a73e8>作者：</font>** Yiran Zhao, Lu Zhou, Ruyi Chen 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> LLM-based multi-agent systems (MAS) are increasingly used in open-ended decision-making and simulation tasks, yet final outputs alone do not reveal whether their judgment, updating, negotiation, and action processes are reliable and aligned with application goals. Cognitive bias offers a measurable diagnostic lens for this gap. We introduce RAIL (Rational- and Human-Anchored Inspection for LLM-based multi-agent systems), a framework for diagnosing cognitive bias in MAS. RAIL uses controlled cognitive-bias probes with rational anchors and empirical human references to construct configuration-aware cognitive profiles, performs representation/inference/action (R/I/A) process attribution, tracks interaction trajectories, and translates selected signals into diagnosis-aligned guidance for external validation. Controlled diagnosis shows that cognitive bias in MAS is a system-level phenomenon: MAS assembly reshapes rather than erases backbone tendencies, and memory, communication, and topology can interact. Across three MAS applications, guidance derived from selected diagnostic signals yields application-aligned, content-specific behavioral changes in some settings, showing that RAIL's diagnostic outputs can remain informative beyond controlled probes.

---


### 334. [Text-Residual Visual Token Pruning for Efficient Vision-Language Models via Reinforcement Learning](https://arxiv.org/abs/2612.10406)

**<font color=#1a73e8>作者：</font>** Huawei Ji, Junran Zhang, Baixi Chen 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Visual token pruning is an important approach to accelerating vision--language models (VLMs). Most existing training-free methods use fixed heuristics to estimate token importance, but their effectiveness varies substantially across architectures and compression budgets. To address these limitations, we propose \textbf{R}einforcement \textbf{L}earning for \textbf{T}oken \textbf{R}eduction (\textbf{RLTR}), which learns token selection directly from feedback provided by the frozen target VLM. This direct feedback allows the pruning policy to account for the characteristics of each VLM architecture. RLTR employs a text-residual pruner that models instruction-conditioned importance as a residual correction to a visual-only estimate, providing a stable optimization path and reducing the learning burden to capturing instruction-dependent importance shifts. To reduce sensitivity to compression budgets, RLTR samples token rankings from a Plackett--Luce policy via Gumbel perturbations and uses their prefixes to construct progressive trajectories from mild to aggressive pruning. The target VLM evaluates the intermediate selections, and rewards collected across stages jointly optimize the entire pruning trajectory. Extensive experiments demonstrate that RLTR advances the empirical Pareto frontier on Qwen3-VL and achieves the most consistent performance--efficiency trade-off across compression budgets on LLaVA-1.5. Our code is available at this https URL

---


### 335. [BizTrans-Bench: A Traceable, Layered Benchmark for Evaluating LLM Translation in Real-World Business Scenarios](https://arxiv.org/abs/2612.10447)

**<font color=#1a73e8>作者：</font>** Yuanchang Luo, Duoyang Li, Hengchao Shang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> The translation capability of large language models (LLMs) has improved rapidly, with open-source models approaching closed-source performance on major language pairs such as Chinese-English. Real business translation, however, is far more varied than existing benchmarks: inputs span plain text, structured documents, web pages, and the output of speech and text recognizers, each with distinct capability requirements. Existing benchmarks are disconnected from business scenarios and their discriminability is saturated. We propose BizTrans-Bench, to our knowledge the first benchmark that taxonomizes business translation input modalities and establishes a traceable derivation chain from business input modality to capability requirements to a layered framework to test sets. Thirteen capability items are organized into three tiers -- Base Fidelity -> Constraint Adherence -> Cognitive Understanding -- and instantiated as 14 test sets. Agents automatically build every item from real-world text with minimal human effort; cyclic enhancement rewrites candidates a strong-to-weak model panel fails to separate, and special-source subsets use real speech- and text-recognizer output without synthetic noise. Experiments on seven systems show overall-average spreads of 22.21 (ZH->EN) and 26.76 (EN->ZH) points: mainstream LLMs are saturated on the Base Fidelity tier but diverge markedly on Constraint Adherence, and the Cognitive Understanding tier is uniformly weak.

---


### 336. [Teaching through Trajectories: Shaping Student Reasoning with On-Policy Distillation](https://arxiv.org/abs/2612.10449)

**<font color=#1a73e8>作者：</font>** Yayuan Li, Shimin Chen, Limeng Qiao 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> On-policy distillation (OPD) provides teacher supervision only at contexts visited by training trajectories. Default student rollouts may therefore offer limited practice of useful behaviors or insufficient exposure to contexts for correction. We systematically study how actively shaping different student trajectories changes these learning opportunities and what students ultimately learn from them. We introduce three strategies for shaping student trajectories in OPD: Concise prompting, Visual Recall, and disagreement-guided sampling (DGS). Our analysis identifies two complementary roles of trajectories: eliciting behaviors for supervised practice and exposing contexts for corrective supervision. We show through theoretical analysis and experiments how cue-conditioned supervision can reinforce student behavior without the cue. Building on these findings, we introduce RollCraft, a plug-and-play framework for designing and composing trajectory-generation strategies. It adapts to different models. Experiments across text and visual reasoning benchmarks, different teacher models, and multiple distillation schemes demonstrate consistent gains in average performance in the evaluated OPD and on-policy self-distillation settings.

---


### 337. [Who Said What to Whom? Recovering Conversation Structure in Videos via Audiovisual and Language Grounding](https://arxiv.org/abs/2612.10461)

**<font color=#1a73e8>作者：</font>** Emilio Villa-Cueva, Santiago Castro, Rada Mihalcea 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We study conversation structure understanding in narrative videos (TV and films) by recovering who said what to whom: linking each utterance to a speaker face and estimating its addressee(s). We propose a framework that uses audiovisual features to link utterances to speaker identities and vision-language reasoning to refine speaker assignments and estimate addressees based in the video context. Our approach outperforms existing Vision Language Models (+14.4 average absolute improvement compared to the best open-weights VLM) and Diarization-based approaches (+11.6 vs the best system) for utterance attribution and addressee prediction (+11.9 vs best open system). Finally, we show that providing models with structured dialogue that includes predicted speaker-role information positively impacts multimodal social reasoning on existing VLMs, including social-dynamics classification and Theory-of-Mind QA.

---


### 338. [3D Human Motion Differencing](https://arxiv.org/abs/2612.10465)

**<font color=#1a73e8>作者：</font>** Shiyao Xu, Benedetta Liberatori, Nikos Athanasiou 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> In this paper, we study the task of 3D human motion differencing: given a pair of similar 3D human motions, the objective is to generate a free-form textual description that captures the differences between them. Motion Differencing has several potential applications, such as generating feedback for motion correction or highlighting stylistic variations. While recent work has begun to generate corrective instructions from pairs of 3D motions, pairwise motion understanding remains underexplored as a grounded comparison problem. Building on this direction, we focus on grounded comparative understanding, identify the involved body parts, characterize their spatial and temporal differences, and suppress motion content shared by the pair. To this end, we propose MotionDelta, a motion-language model that explicitly captures the fine-grained, body-part-aware, and spatially consistent motion differences through a dedicated difference encoder and explicit body-part supervision. Furthermore, we establish a dedicated evaluation benchmark by repurposing the MotionFix dataset originally collected for text-driven motion editing, along with protocols and metrics to systematically evaluate the quality of motion difference description. Experiments show that MotionDelta consistently outperforms a variety of baselines over motion-, video-, and language-based methods, especially in difference description and body-part localization, demonstrating a solid step toward explicitly modeling and evaluating structured differences with natural language.

---


### 339. [MapVLM: Hierarchical Map Understanding from Spatial Perception to Route-Level Reasoning](https://arxiv.org/abs/2612.10468)

**<font color=#1a73e8>作者：</font>** Guikai Xi, Deng Wang, Yue Liu  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Maps are a distinct visual modality, conveying geographic information through symbols, labels, road networks, and spatial layout rather than natural appearance. Although general vision-language models (VLMs) excel on natural images, they still perform poorly on map images. Existing studies mainly evaluate this limitation using heterogeneous task formulations, while adaptation efforts remain task-specific. This leaves neither a widely adopted definition of the capabilities a unified map-understanding model should acquire nor a common basis for training and evaluation. To address this gap, we propose a three-level capability hierarchy comprising spatial perception, relational understanding, and route-level reasoning. Building on this hierarchy, we construct MapCogBench, a large-scale benchmark over map images from a navigation map service that supports unified training and evaluation across 11 tasks, with about 600K training and 9K test samples. We then train MapVLM based on Qwen3-VL-8B using multi-task supervised fine-tuning followed by reinforcement learning. Despite its 8B size, it surpasses four proprietary models across all 11 tasks, especially on route-level reasoning, where accuracy rises from near zero in the base model to over 0.7. Cross-level analyses reveal positive transfer from lower-level to higher-level tasks, showing that the hierarchy is more than a ranking by task complexity. Although the hierarchy may appear to motivate a phased lower-to-higher schedule, joint training across all levels yields better performance on two backbones, indicating that a capability hierarchy need not be mirrored in the training schedule.

---


### 340. [PERA: Polarity-Aware Example Retrieval-Augmented Framework for Peer Review Rebuttal Generation](https://arxiv.org/abs/2612.10478)

**<font color=#1a73e8>作者：</font>** Hanqing Yu, Zijie Wang, Junjie Huang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Academic peer review rebuttal generation requires authors to strategically persuade reviewers by leveraging effective argumentation patterns while avoiding ineffective ones. Existing approaches for academic rebuttal generation largely treat rebuttals as undifferentiated text, resulting in generic and less targeted responses. We propose PERA, a polarity-aware retrieval-augmented framework that categorizes historical review--rebuttal pairs by rebuttal polarity, defined through post-rebuttal reviewer score changes, and retrieves relevant examples to guide generation. PERA employs a three-stage pipeline that integrates structural pattern matching, fine-grained semantic search over reviewer concerns, and retrieval-augmented generation. Experiments across five large language model backbones demonstrate consistent improvements over baselines across automatic, LLM-based, and human evaluations. Further analyses show that positive-polarity examples contribute most substantially to performance gains, while negative-polarity examples provide complementary guidance by highlighting ineffective rebuttal strategies. Overall, PERA assists researchers in crafting targeted rebuttals by learning from successful and failed historical cases.

---


### 341. [MuR2: Mutually Guided Retrieval and Reasoning in GraphRAG for Knowledge Graph Question Answering](https://arxiv.org/abs/2612.10481)

**<font color=#1a73e8>作者：</font>** Qian Guo, Yajing Wu, Yongqiang Tang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Graph-based Retrieval-Augmented Generation (GraphRAG) supports Knowledge Graph Question Answering (KGQA) by retrieving relational evidence with a Graph Neural Network (GNN) for Large Language Model (LLM) reasoning. However, in most GraphRAG frameworks, retrievers and LLM reasoners often make key decisions at separate stages, which can leave evidence selection semantically misaligned with the reasoner's interpretation of the question. To this end, we propose MuR2 (Mutually Guided Retrieval and Reasoning), which uses language semantics to guide GNN retrieval and retrieved relations to guide LLM question decomposition. Specifically, to provide feature-level semantic supervision beyond answer-entity labels, MuR2 aligns projected final states of reachable correct-answer entities with frozen semantic features during training. Further, we combine entity scores with maximum accumulated path relevance in both the intermediate ranking loss and final candidate ranking. In turn, MuR2 constructs reference questions from retrieved path facts and selects them by question relevance and candidate rank, helping the LLM formulate subquestions that correspond to the available graph evidence. Extensive experiments on KGQA benchmarks demonstrate the effectiveness of MuR2, achieving state-of-the-art performance in both H@1 and F1 among the compared GraphRAG methods under identical settings.

---


### 342. [IoT-PRISM: CICIoT2023, CICIoMT2024 and CIC IIoT 2025 Rebuilt from Their Packet Captures, with Sender-Derived Labels, Leakage-Controlled Splits and Flow Features for Intrusion Detection](https://arxiv.org/abs/2612.10484)

**<font color=#1a73e8>作者：</font>** Hassan N. Noura, Ola Salman  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> CICIoT2023, CICIoMT2024 and CIC IIoT 2025 are widely used intrusion detection benchmarks for IoT, medical-IoT and industrial-IoT networks. The published features of CICIoT2023 and CICIoMT2024 suffer from inaccurate traffic labelling, data leakage and limited feature representation. This work rebuilds the three datasets from their packet captures (4,482,456,728, 687,226,201 and 488,163,230 packets) using a unified extractor and releases them as IoT-PRISM, with four contributions. (1) Labels: each one-second bidirectional flow record carries a rule-derived reference label, preserves the original capture label and distinguishes ordinary traffic from attack traffic. (2) Leakage: fixed temporal splits with state-reset gaps prevent record, flow and historical context overlap. (3) Features: 209 documented features in eight groups describe each record and its 10-60 s context. A weighted audit of 782 sampled records by language-model reviewers confirms more than 99.99% of attack-labelled records and at least 98.2% of reference-benign records. (4) Combination: the three datasets share a unified feature schema and attack nomenclature. On CICIoMT2024, correcting labels reduces the benign false-positive rate from 8.11% to 0.36%, while the flow features improve category macro F1 from 0.770 to 0.920. IoT-PRISM (release 1.3) contains 27,780,501, 2,177,296 and 11,149,118 flow records, alongside corrected window records and sampling frames. Five benchmark tasks with reference results are provided. These datasets support controlled detector comparisons on laboratory traffic rather than claims of performance in deployed networks.

---


### 343. [Where Should the Next Sample Go? A Marginal-Gain Policy for Budgeted Self-Consistency](https://arxiv.org/abs/2612.10487)

**<font color=#1a73e8>作者：</font>** Siyang Wang, Ziwei Wang, Dongjin Wang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Self-consistency improves language-model reasoning by voting over sampled answers, but uniform sampling spends the same number of samples on every question. We study budgeted self-consistency: a batch of questions shares one token budget, and after every response a controller decides which question receives the next sample. The one-step value of a sample is the signed change in vote correctness, since a new answer can correct the leader or overturn a correct one, and it factors into the probability that the leader changes and the conditional benefit of that change. We predict this gain with a ridge model on three prefix features (sample count, vote margin, and whether the latest answer agrees with the leader), divide it by a running token-cost forecast, and sample greedily. Adding seven further vote and length features does not lower cost: the ten-feature predictor needs more tokens at 20 of 24 transfer targets, and we show that a predictor with lower squared error can be a strictly worse allocator. Across twelve source-to-target transfers over seven answer pools from Qwen2.5-1.5B and Qwen2.5-7B, the policy reaches matched accuracy with 29.8% fewer tokens than uniform sampling and, on average, 12.7% to 24.9% fewer than five adaptive baselines (Blend-ASC and PETS-Online, respectively). At matched accuracy, the ten-feature predictor requires more tokens than the three-feature predictor at 20 of 24 transfer targets.

---


### 344. [Style, Not Capability: Question-Type Invariance Reveals What Distillation Transfers](https://arxiv.org/abs/2612.10488)

**<font color=#1a73e8>作者：</font>** Jiawei Xin, Minjie Chen  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Domain-specific distillation often regenerates a teacher's answers with a stronger model, reporting the resulting score gains as capability gains. We show that this interpretation can be misleading. Using a full-data 2x2x2 provenance ablation (SFT background x chain-of-thought source x final-answer source; 8 cells, 7,999 training rows each) on Qwen3.5-9B, with 64,000 generations scored by four LLM judges, two of which produced the training corpora (249,200 valid judgments), we find that the gain is driven primarily by output format rather than reasoning capability. Regenerated answers contain markdown in 97.0% of training rows versus 0.0% for original answers; students inherit this deterministically (95.9-98.1% vs. 0.0% in thinking mode). A classifier recovers the answer source with AUC 1.000 after removing length and 0.999 on a length-matched subsample, so the fingerprint is format, not verbosity. Crucially, the effect is invariant to question type: it is as large on factoid questions requiring no reasoning as on reasoning questions, and it vanishes entirely without thinking. A direct intervention confirms the mechanism: stripping markdown markers while preserving every character of prose collapses one judge's measured effect from +0.192 to +0.005, while two other judges are essentially unaffected. By scoring dimension, the gain is largest on completeness and professionalism and smallest on faithfulness, where the corpus producer reports five times the others' effect; claim-level verification confirms a modest factual-grounding gain independent of formatting. We conclude with a reporting protocol: stratify by question type and decoding mode, report answer length and formatting, and avoid relying on a single judge from the model family that produced the distillation data.

---


### 345. [Rethinking Connectome Proofreading: An Evidence-Gathering Vision-Language Agent Surpasses Trained Detectors](https://arxiv.org/abs/2612.10489)

**<font color=#1a73e8>作者：</font>** Weidong Guo, Jiaheng Dai, Hantao Zhang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Proofreading, the correction of segmentation errors, is essential for reconstructing connectomes from electron microscopy (EM) and thus for understanding neural circuits. Existing methods classify fixed views of each candidate site with detectors trained on annotated errors, whereas expert proofreaders navigate the EM volume and weigh the evidence they find. We therefore formulate proofreading as evidence gathering and introduce EM-Agent and its environment EM-Arena. EM-Agent is a frozen vision-language model (VLM) that selects its own views of the raw EM volume in EM-Arena and assesses them against written evidence criteria. For example, a membrane separating two parts of an object is admissible evidence of two cells only if it persists across consecutive EM sections. Each decision is returned as an evidence chain, with every claim linked to the views it cites. On merge errors in mouse visual cortex, EM-Agent achieves an AUROC ($\times100$) of 88.1, compared with 82.7 for the best of five trained detectors and 69.1 for the same VLM given that detector's fixed views. It also surpasses the detectors on a fly brain, on another mouse-cortex volume and on split errors. These observations challenge the reliance on detectors trained on annotated errors, and we expect them to encourage a rethinking of proofreading as evidence gathering. EM-Arena is available at this https URL the test sets built from public data and their evidence chains will be released.

---


### 346. [Revealing Object Localization Mechanisms via Implicit Coordinates and Scale in LVLMs](https://arxiv.org/abs/2612.10504)

**<font color=#1a73e8>作者：</font>** Zhichao Sun, Yidong Ma, Gang Liu 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Understanding object position and image scale is fundamental to object localization in Large Vision-Language Models (LVLMs). Yet, how they encode such spatial information is still not well understood. In this paper, we uncover two distinct mechanisms underlying these spatial attributes. We show that object position is encoded by a sparse subset of visual tokens. Through theoretical analysis of Rotary Position Embeddings (RoPE), we identify an implicit coordinate system whose real- and imaginary-axis references can be determined in closed form. The corresponding visual tokens, termed Implicit Visual Coordinates (IVC), play a crucial role in localization: removing background tokens substantially degrades grounding accuracy, while reinstating only the 10% of IVC tokens largely recovers the performance. In contrast, image scale is encoded through the absolute position embeddings (abs-PE) of the vision encoder rather than a specific subset of tokens. Padding the input image systematically contracts predicted bounding boxes. This effect persists even after padding tokens are removed. Remapping the abs-PE of retained tokens to the original unpadded grid restores the correct scale. Based on these findings, we develop IVC-Prune, a training-free, prompt-aware token pruning method that preserves both semantically relevant foreground and IVC tokens. Across five representative LVLMs and twenty benchmarks, IVC-Prune removes 50% of visual tokens while retaining over 99% of vanilla performance. We further extend the approach to video with IVC-Prune+, which adaptively allocates the token budget across frames and achieves vanilla accuracy using only 10% of the visual tokens. The source code is available at this https URL.

---


### 347. [LoopSeer: Budgeted Forest Verification for Looped Mixture-of-Experts Language Models](https://arxiv.org/abs/2612.10513)

**<font color=#1a73e8>作者：</font>** Muhan Xiao, Shijian Li  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Looped Mixture-of-Experts (Looped MoE) models scale test-time reasoning by iterating a shared sparse core, yet decoding remains bottlenecked by expert memory bandwidth as each pass loads every expert activated across candidate tokens. We introduce LoopSeer, a lossless, training-free speculative decoding framework addressing three obstacles. First, it aligns drafter feature extraction layers to matching prelude, core, and coda stages across loop counts. Second, since wide draft trees stall once expert loading cost outweighs the gain from extra accepted tokens, it locks a hardware-matched budget and allocates slots globally across requests by survival score. Third, it verifies all passes synchronously using causal short convolution windows along each token's root-to-node path, preventing sibling corruption in flat buffers. Across two Inkling 2 Mini family checkpoints on 4 reasoning and coding benchmarks, LoopSeer delivers up to 2.37x single-request speedup with an external drafter, over twofold native speedup with zero external weights, and 1.47x to 2.22x batched speedup up to 1,837 tok/s with top dynamic throughput.

---


### 348. [BioMedEureka: Turning Real-World Patient Journeys Into A Self-Improving Biomedical Discovery Engine](https://arxiv.org/abs/2612.10515)

**<font color=#1a73e8>作者：</font>** Alejandro Lozano, Jeya Maria Jose Valanarasu, Peniel Argaw 等 14 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> In this paper, we present BiomedEureka, a self-improving agentic AI framework that aims to turn population-scale real-world patient data from passive observations into an active discovery engine. The key idea is to leverage real-world clinical outcomes as verifiable rewards in reinforcement learning, enabling a large language model (LLM) to efficiently explore the exponentially large hypothesis space and discover clinically meaningful patient subgroups and candidate mechanisms of action. To evaluate the efficacy of BiomedEureka, we conducted a case study on oncology at Providence, a large health system with 51 hospitals and over 1,000 clinics across seven U.S. states, constructing 51 cancer type-treatment cohorts from more than 36,000 patients spanning 8 cancer types and 29 drugs. BiomedEureka explored multimodal patient data, including clinical records, laboratory values, tumor genomic sequencing, immunohistochemistry, HLA typing, and tumor-microenvironment features derived from H&E pathology slides, to identify statistically supported associations that stratify patients by survival outcomes.
Initialized with a standard open-weight language model, BiomedEureka uses self-improving reinforcement learning to discover more than twice as many such associations as frontier models like GPT-6.2 Astra. A literature search of more than 332 million scientific documents found no prior report for 82% of BiomedEureka's statistically supported associations. These include a TP53/PD-L1-defined subgroup associated with longer survival on nab-paclitaxel compared to solvent-based paclitaxel in lung cancer; a previously unrecognized SMAD4-TCF7L2 prognostic interaction in colorectal cancer that was not apparent from either marker alone; and a three-biomarker combination of low tumor mutational burden and absence of FGF3 and RECQL4 alterations associated with longer survival on ribociclib in breast cancer.

---


### 349. [Mental Chronometry for Vision-Language Models: Claims of Spatial Simulation Need Controlled Cost Curves](https://arxiv.org/abs/2612.10529)

**<font color=#1a73e8>作者：</font>** Tirtho Roy, Ushashi Bhattacharjee  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language models are now evaluated on mental rotation tests, and they are increasingly described in the language of imagery. However, accuracy alone cannot show that a model simulates, imagines or mentally transforms space, because different processes can produce the same accuracy curve. A rising cost curve is not sufficient either, since a model may narrate a rotation, or retry a hard item, without updating any spatial state. We argue that such a mechanism claim should rest on how the reasoning cost of the model changes with the size of a controlled transformation, together with tests that exclude the rival explanations of that change. Building on mental chronometry, we specify a measurement contract, four rival accounts, five tests and a ladder that ties each permitted claim to the tests it has passed. Moreover, a short analysis shows that fixed-cost retries produce a rising curve with no per-degree work, and we derive two checks that separate this account from stepwise updating. The proposal applies only to mechanism claims, and it treats a steep curve as a description rather than a merit.

---


### 350. [Strict Stability Limits Reliable Counting with Test-Time Gradient Updates](https://arxiv.org/abs/2612.10530)

**<font color=#1a73e8>作者：</font>** Yunhe Li, Tao Jiang, Haoyu Zhang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> A test-time training (TTT) layer can produce prediction errors that alternate in sign and shrink with each repetition of the same input. We derive a length-independent bound on output switches at a fixed positive readout margin for strictly stable layers with possibly nonconvex losses. The layer can sustain only finitely many consecutive parity switches when the rounding error per update stays below a sharp threshold. We then consider bounded stacks of these layers with continuous updates, convex losses, and no momentum. Any automaton they encode with one separated state code for all input lengths has an aperiodic transition monoid. When a stack also includes finite-state attention, every simple group divisor of the encoded transition monoid divides the transition monoid of some attention layer. We establish this divisibility for exact joint codes and for separated invariant layerwise cells with finite control and a joint decoder. We construct one TTT-Linear layer that composes reflections at the stability boundary to solve the word problem for the symmetric group $S_5$. Four language models show near-chance balanced accuracy on modular counting over 16-64 moves and exceed the 50% chance baseline on matched binary resets. We edit a command for one of two lamps and query its state after the next flip. All four models show positive mean correct-answer log odds when the other lamp flips and near-zero mean log odds when the queried lamp flips after the same delay. Qwen3.5-27B retains a positive mean edit effect through the next toggle in a single-lamp test with 32-48 waits per gap. The mean becomes negative when we mask attention to earlier moves.

---


> [!TIP]
> 当前位于：**301-350**（第 7/12 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | **301-350** | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-558](./part-12.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
