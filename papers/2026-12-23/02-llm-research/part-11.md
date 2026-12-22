# 🧠 大模型相关研究 | 2026年12月23日

> 本类共 **578** 篇论文：已确认 **530** 篇，待复核 **48** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**501-550**（第 11/12 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | **501-550** | [551-578](./part-12.md)

---

### 501. [CloudOpsBench: Evaluating AI Agents on Real-World Cloud Operations Tasks](https://arxiv.org/abs/2612.35297)

**<font color=#1a73e8>作者：</font>** Quinn Burke, Antonio Mejia, Ang Chen 等 15 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> AI agents excel at programming tasks, but whether they can perform DevOps engineering, a coding-adjacent task, remains unclear. We present CloudOpsBench, a benchmark of 45 cloud operations tasks ranging from decommissioning projects, securing access, migrating services, configuring resources and monitoring, to repairing failures. Each attempt runs against a high-fidelity AWS emulator and is programmatically graded on the final state of the environment, action safety, and cost. Our findings show that even the best agents are not yet capable DevOps engineers. Across ten models and six agent harnesses, the best configuration passes 61% of its attempts, most pass fewer than half, and 18% of the attempts that pass take an unsafe action. Of the failed attempts, at most 1.8% arose from missing knowledge of a service, while 84% surveyed only part of the environment and 95% claimed the task was complete, yet only 9% ran a final check that could have revealed the failure. Thus, the gap lies not in what agents know about the cloud, but in how they discover the environment and verify their work. We discuss the implications of this benchmark and release it in open source.

---


### 502. [TOFU: Tokens or Fragments of UTF-8? Inspecting Tokenizer Vocabularies at the Byte Level](https://arxiv.org/abs/2612.35311)

**<font color=#1a73e8>作者：</font>** Junhong Liang, Ethan Pan, Yizhan Huang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Byte-level tokenizers can encode any string, but they store only some characters as whole tokens and spell the rest with fragments of their UTF-8 bytes. Which characters are stored whole is a property of the vocabulary that existing tools, built around segmenting a given text, do not show. We present TOFU, an open-source browser tool that lays out each Unicode block by its UTF-8 byte structure and shows, for every character, whether a tokenizer stores it whole and, if not, how it is split. Applying it to eight widely used tokenizers, we find that coverage follows language priorities more than vocabulary size, and that it separates vocabularies that add to the extra bytes UTF-8 gives to non-Latin scripts from those that absorb them. The byte view also shows that Unicode order decides which Han characters share a byte prefix, and reordering the block gives small gains for small byte-level language models.

---


### 503. [SPAR: Selective and Proactive RAG for Low-Latency Streaming SpeechLLMs](https://arxiv.org/abs/2612.35317)

**<font color=#1a73e8>作者：</font>** Mahmoud Al Ismail, Yangyang R. Xia  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Retrieval-augmented generation (RAG) extends the factual reach of speech language models (SpeechLLMs). Recent speech RAG systems search while the user is speaking but always wait for the result, adding latency even when the model could answer correctly from parametric knowledge. We propose SPAR, a framework that fine-tunes a streaming SpeechLLM for selective and proactive RAG. While the user is speaking, the model initiates retrieval as soon as the partial question is specific enough (proactive). It then drafts an answer and judges whether it can be trusted, waiting for the retrieved passages only when its own knowledge falls short (selective). On two spoken QA datasets, SPAR matches the accuracy of streaming baselines that always retrieve, proactively or at the end of the question, while answering 19-34% of questions without waiting for retrieval. With 3 s of added search latency, it lowers mean time to first token by up to 1.15 s.

---


### 504. [Revisiting and Expanding Circuit Overlap Metrics via a Compositional Penguins Task](https://arxiv.org/abs/2612.35319)

**<font color=#1a73e8>作者：</font>** Daniel Palamarchuk, Zhongzheng Xu, Sarah Wiegreffe  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Understanding whether large language models (LLMs) reuse circuit components/mechanisms across tasks is a central question in mechanistic interpretability. However, circuit overlap does not always predict the ability for one task to perform another, known as cross-task faithfulness (CTF), and comparisons across disparate tasks obscure whether this discrepancy reflects differences between task families, between tasks within a family, or variants of the same task. We introduce a novel penguin tracking benchmark spanning two task families, four tasks, and 144 minimum-difference variants to study circuit reuse under controlled task variation. We extend overlap metrics to include importance-weighted and unweighted intersection-over-union (IoU), recall, and Graph Edit Distance (GED). Directed and weighted metrics correlate more with CTF when comparing task variants, while IoU and GED are indistinguishable. Localized comparisons reveal components responsible for cross-task performance that whole-circuit overlap and CTF hide. Task-level differences, such as output format and entity tracking direction, alter early and late-layer overlap, with cross-circuit stitching identifying which layer-specific components causally impact cross-task performance. Together, these findings highlight the value of controlled task variation and localized, importance-aware circuit comparisons for understanding cross-task mechanism reuse.

---


### 505. [Fusion.BiTab: Scalable Integration of Bi-dimensional Tables](https://arxiv.org/abs/2612.35320)

**<font color=#1a73e8>作者：</font>** Gyanendra Shrestha, Sai Ganesh Akula, Todor Ivanov 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Data Fusion, a fundamental challenge in Data Management, aims to reconcile heterogeneous information representations across data sources to enable unified access to both schema-level and instance-level data. Traditional approaches are typically tailored to specific domains, supervised, and limited in scalability. In contrast, LLMs provide a domain-independent, unsupervised alternative, however, being much less accurate on complex (semi-)structured data compared to text. Here, we introduce this http URL, a novel, scalable, domain-independent LLM-based Data Fusion system for both relational and Bi-dimensional tables. By combining novel Fusion Operators with an AI-driven multi-objective (accuracy, cost, or latency) Fusion Optimizer, the system mitigates LLM-induced hallucinations and achieves high accuracy even on large Bi-dimensional tables leveraging a novel partitioning this http URL evaluate this http URL on seven large-scale datasets, demonstrating up to a 55.24% improvement in F1 over vanilla LLMs on key downstream tasks, including Instance-level Merge, and up to a 41.9% improvement in schema matching F1 over state-of-the-art (SOTA) systems.

---


### 506. [When Does the Prediction Goal Change the Next Intervention?](https://arxiv.org/abs/2612.35324)

**<font color=#1a73e8>作者：</font>** Patrick Cooper, Alvaro Velasquez  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> When does an experimenter need to clarify which outputs matter? For Gaussian responses on a known causal graph, we give a finite test for whether one intervention maximizes predictive information across a range of priorities and scales. A setting can win at both ends of a scale interval and lose in between. For one output, we prove a sharp bound on how often two settings can exchange rank. At equal priorities, our test confirmed stability on 52 of 64 simulated menus, compared with 33 for a simple margin test. Changing priorities alone could reverse 45 choices. Across 192 systems, the planner met our improvement criterion in seven of 16 comparisons with other objectives. On 32 other systems, a frozen language model read 56 of 64 synthetic work orders correctly. Relative to equal priorities, geometric mean normalized prediction error on the 24 requested outputs fell by 48% with the model and by 59% with the goal supplied directly. Both approaches increased error averaged over all 48 outputs. The model's advantage over a tailored phrase rule was uncertain (error ratio 0.702, 95% interval 0.490 to 1.005).

---


### 507. [Language-Reasoning JEPA: A Latent World Model for Planning over Language](https://arxiv.org/abs/2612.35332)

**<font color=#1a73e8>作者：</font>** Filipe Laitenberger, Patrick Haller, Alan Akbik  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Language models solve reasoning problems by generating one step after another, each according to its likelihood, without an explicit prediction of what a step would lead to before it is taken. In visual planning, such predictions are provided by action-conditioned joint-embedding predictive architectures (JEPAs), which predict the latent representation of the state that follows an action, so that a planner can search for actions with an outcome close to the goal. We transfer this approach to language, where a single sentence reveals only part of the problem state and where many different sentences can describe the same state. We introduce Language-Reasoning JEPA (LR-JEPA), which treats each derivation step as an action and is trained from scratch to predict the embedding of the sentence that results from it. Its energy head is trained jointly by temporal-difference learning and estimates how many steps remain until the problem is solved. At test time, a planner imagines the outcomes of candidate step sequences in latent space and executes the first step of the sequence for which the imagined states receive the lowest energy. We evaluate the method on chains of deductions and on arithmetic over dependency graphs, both presented as text. LR-JEPA solves all deduction problems with few unnecessary steps, including problems longer than those seen during training, whereas language models trained on the same solutions are optimal at the trained lengths and rarely solve the longer problems within the same step budget. The latent space is informative for planning even without this head, since a planner that only minimizes the distance to the embedding of the solved problem solves more arithmetic problems than a random policy and an untrained network. These results are a first step toward world models with which the consequences of a reasoning step can be evaluated before the step is taken.

---


### 508. [Meaning Changes: Creating French Corpora of Discourse Connectives and Relations across Genres](https://arxiv.org/abs/2612.35336)

**<font color=#1a73e8>作者：</font>** Fatou Sow, Yannick Toussaint, Mathieu Constant  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Discourse connectives indicate relations between units but their interpretation can vary across contexts and genres. Existing discourse annotated resources are predominantly based on written and journalistic data, limiting the study of connective meaning in other types of discourse. We introduce two French corpora annotated with discourse connectives and their relations: one based on newspaper articles from Le Monde and Le Monde Diplomatique, and one based on online discussions from Wikiconflit and mainly Reddit. Both datasets include monosemous connectives and disambiguated occurrences of polysemous connectives. We describe the annotation protocol, analyze the linguistic properties of the resulting resources and evaluate Large Language Models (LLMs) on relation classification in context.

---


### 509. [Verification Loops in Agentic Workflows: When They Help, When They Hurt, and Where to Place Them](https://arxiv.org/abs/2612.35337)

**<font color=#1a73e8>作者：</font>** Nhan Pham, Harikrishna Sivvala, Manisha Verma 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Verifier-gated loops can repair errors or damage correct work in agentic workflows. We establish conditions under which locally non-harmful loops jointly preserve final accuracy relative to one-pass execution, under binary correctness and stated dependence assumptions. In chains with fixed conditional mechanisms and input-independent loop rates, isolated local non-harm checks suffice when downstream steps are at least as accurate on correct inputs as on wrong ones. For general directed acyclic graphs (DAGs), our guarantee requires non-harm for every parent-correctness configuration. Counterexamples show how local improvements can be reversed downstream and why pooled checks across task types can fail. We analyze fixed-round loops and stopping at first acceptance, and derive criteria for loop placement, verifier quality, and certification from finite data. Lean~4 with Mathlib checks central results under these assumptions; written extensions are identified separately. Exploratory experiments on Grade School Math 8K (GSM8K) found equal observed accuracy across four policies and the lowest realized cost for one-pass generation. A controlled tool-call study compares checking and repair policies across several settings with injected errors.

---


### 510. [SightFirst: When Reasoning Amplifies Visual Sycophancy](https://arxiv.org/abs/2612.35340)

**<font color=#1a73e8>作者：</font>** Zuowei Zhang, Siyuan Li, Xiaotian Li 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> More reasoning can coincide with higher observed neutral agreement yet leave a vision-language model easier to sway. We study this tension on portraits and other photographs by telling models that peers prefer the image they initially ranked lower. Holding Doubao's weights and prompt templates fixed, we vary only its reasoning effort, always placing the social target opposite the neutral choice. On AVA, raising effort from minimal to medium lifts neutral agreement numerically from 71.7% to 83.3%, while social reversals nearly double from 30.0% to 58.3%. In 22 of 32 audited reversals, both annotators found that the model recast a visual strength as a weakness, or vice versa, without endorsing the peer opinion. Our method, SightFirst, records visual evidence and a preliminary comparison before revealing social cues. Across five models, SightFirst-Full averages 3.3% self-reversals on eligible social comparisons and 76.4% required switching when new task requirements favor the other image. Code and prompts are available at this https URL.

---


### 511. [Agentic AI in System Identification: An Extensive Benchmark Study](https://arxiv.org/abs/2612.35346)

**<font color=#1a73e8>作者：</font>** Matteo Rufolo, Dario Piga, Marco Forgione  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Agents based on large language models are increasingly used to automate scientific workflows, from literature review to experimentation and data analysis. In system identification, the recently developed Autonomous System Identification Agent (ASIA) has shown promise in automating the design and training of dynamical models. This paper assesses the versatility of ASIA across ten benchmark problems from the Nonlinear Benchmark repository using a fixed search protocol and computational budget. For each benchmark, ASIA adapts its search strategy, proposing architectures and training procedures that range from physics-informed and grey-box models to black-box neural networks. The resulting models achieve performance competitive with the state of the art on nearly all benchmarks, demonstrating ASIA's ability to address heterogeneous nonlinear system identification problems.

---


### 512. [The Cost of Sounding Different: Accent Bias in Audio Language Models](https://arxiv.org/abs/2612.35377)

**<font color=#1a73e8>作者：</font>** Aruna Srivastava, Orevaoghene Ahia, Li Lucy 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Audio language models (LMs) are now integrated into high-stakes, decision-oriented settings: hiring pipelines, oral assessments, and language proficiency tests. Prior work in natural language processing has primarily focused on how LMs respond to socially-driven textual variation. With the growing use of LMs that natively process audio, similar robustness and fairness issues arise for speech variation. In our work, we examine how accent variation in English inputs affects audio LMs' assessments of speakers. We evaluate six audio LMs on speech across five accent groups: American, British, Chinese, Indian, and Nigerian English. We find that several LMs assign lower speech delivery scores to Chinese- and Nigerian-accented speakers, regardless of content quality. At the individual level, delivery scores correlate negatively with acoustic distance from American English across three widely-used models (Spearman $\rho = -0.35$ to $-0.66$, all $p < .05$), suggesting that English speech is scored against an implicit American acoustic norm. Even though models are able to transcribe the speech in our studies, their assessment and perceptions of speakers may result in allocational harm. We release our code and corpus to support future analyses of bias in audio LMs.

---


### 513. [BeyondDRC: Stress-Testing LLM Agents Against Human Experts in Analog IC Layout](https://arxiv.org/abs/2612.35410)

**<font color=#1a73e8>作者：</font>** Xintian Li, Zhishuai Zhang, Lu Jie  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Passing basic verification covering DRC, LVS, parasitic extraction, and post-layout SPICE simulation is the standard success criterion for LLM-generated analog IC layouts. Yet "verified" agent layouts can still fail or degrade severely under layout-dependent and reliability effects. Existing benchmarks miss this gap: they lack open same-verifier human references and grade visible specs, area, or geometric heuristics rather than stress-induced circuit degradation. We introduce BeyondDRC, an open benchmark of 30 SkyWater SKY130A analog circuits anchored by 248 hours of full-custom human-expert reference layouts. BeyondDRC scores verified layouts with Stress-Win%, a strict Pareto win rate built on five representative, deterministic first-order physical stress tests: via redundancy, electromigration, resistive substrate coupling, process gradient, and well proximity effect. Across 270 runs of nine LLM agents, frontier models pass basic verification on 86.7%--100% of circuits, whereas all six non-frontier models fail every large circuit (>60 devices). Under held-out stress evaluation, however, 94.5% of passing agent layouts fall behind human experts on at least one stress test. Omission of via redundancy is near-universal, and even beyond vias, 45.9% still trail on at least one of the other four physical stress tests. Overall, human experts lead the strongest agent by a significant 15.0 percentage points on Stress-Win%. Finally, we evaluate test-time interventions to close this gap. Visual feedback alone fails to reduce stress-test losses, while in-loop stress diagnostics face high solver runtimes and tend toward reactive local patches. By contrast, concise layout guidelines sharply cut these losses at zero stress-solver cost.

---


### 514. [SumReason: A Benchmark for Reasoning-Driven Query-Conditioned and Standard Video Summarization](https://arxiv.org/abs/2612.35415)

**<font color=#1a73e8>作者：</font>** Mario Barbara, Amir Mallak, Giries Abu Ayoub 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video summarization benchmarks have largely evolved along two disconnected tracks: standard summarization datasets that assume a single notion of importance, and query/text-conditioned datasets whose queries often reduce to simple object or concept retrieval/matching. As a result, current benchmarks do not adequately test whether models can adapt summaries to user intent or perform the temporal, semantic, and knowledge-based reasoning required in realistic settings. We introduce SumReason, a unified benchmark for both standard and query-conditioned video summarization that explicitly targets this gap of reasoning-intensive video understanding. The dataset contains 37 videos, 60 video-query pairs, and 25 query-independent annotation sets, with 850 total annotations from 10 annotators. Its query hierarchy spans Direct Visual, Temporal Reasoning, High-Level Semantic Understanding, and External Knowledge Reasoning, and is designed to shift focus toward both salient and secondary events. SumReason combines strong annotation reliability with increased task difficulty: it achieves higher inter-annotator agreement than legacy benchmarks in the standard setting, while query-conditioned summaries overlap with standard summaries by only 30--40% on average, confirming substantial query-induced semantic shifts. Across extensive evaluations of >15 video summarization methods and frontier open- and closed-source MLLMs, current systems exhibit substantial limitations on SumReason: standard summarization methods show markedly smaller gains than on established datasets, while MLLMs reveal a persistent reasoning gap in the query-conditioned setting. We position SumReason as a benchmark for studying intent-aware summarization moving beyond surface-level visual matching.

---


### 515. [Optimal LLM Scheduling: What Is Impossible vs. What Is Achievable](https://arxiv.org/abs/2612.35423)

**<font color=#1a73e8>作者：</font>** Jerry Bao  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Up to now, formulating an LLM scheduling algorithm that approaches the mean end-to-end request latency of the optimal scheduler has remained an open problem. Currently, the strongest-known performance guarantees are achieved by clairvoyant schedulers, which are schedulers that know the output lengths of requests ahead of time. However, even the Smallest Volume First (SVF) scheduling algorithm, a state-of-the-art clairvoyant scheduler, only guarantees that its latency is no more than approximately $3\times$ that of the optimal scheduler -- a relatively loose bound. In this paper, we investigate two fundamental open problems in LLM scheduling theory: 1) Does there exist any non-clairvoyant scheduler that approaches the optimal latency scheduler's performance? 2) How does one construct a scheduler that approaches the performance of the optimal latency scheduler? We prove that the answer to the first question, as it turns out, is "no". Subsequently, we introduce a clairvoyant polynomial-time scheduler called Time-Asymmetry, the very first LLM scheduling algorithm to provably approach the optimal latency scheduler's performance on nontrivial request workloads. Indeed, given that solving for the exact optimal scheduler is known to be strongly NP-hard, polynomial-time asymptotically optimal schedulers like Time-Asymmetry may be the best schedulers one can theoretically hope for. Finally, through simulations, we empirically demonstrate that Time-Asymmetry outperforms contemporary LLM scheduling algorithms that have some of the strongest proven latency guarantees at the time this paper was written. Moreover, the contemporary scheduling algorithms we benchmarked against were themselves clairvoyant, giving Time-Asymmetry no unique informational advantage.

---


### 516. [Intellect-4](https://arxiv.org/abs/2612.35428)

**<font color=#1a73e8>作者：</font>** Prime Intellect Team, Konstantin Ntounas, Mika Senghaas 等 37 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> How well open-weight models handle long-running agentic work depends on co-designing post-training data, environments, agent harnesses, and reinforcement learning (RL) infrastructure. We present INTELLECT-4, a 284B-parameter Mixture-of-Experts model post-trained from DeepSeek-V4-Flash-Base on a single unified stack spanning data generation, supervised fine-tuning, asynchronous RL (1,130 steps, 9.5 days on 456 B200 GPUs), and evaluation. We open-source the model weights on Hugging Face alongside the core stack: prime-rl, verifiers, and prime-agent. We train INTELLECT-4 in prime-agent, so it operates natively as a recursive language model (RLM): writing Python in a persistent kernel, calling tools from code, compacting context beyond the context window, and delegating subtasks to sub-agents. Across 14 agentic benchmarks covering coding, knowledge work, and frontier environments, INTELLECT-4 outperforms DeepSeek-V4-Flash-0731 (post-trained from the same base model) on 13 of 14 suites, ranks first overall and on seven individual suites among six evaluated open-weight models, and defines the overall score-versus-inference-cost Pareto frontier. In cross-harness evaluations holding INTELLECT-4 weights fixed, model-harness co-training pays off directly: running natively as an RLM inside prime-agent places INTELLECT-4 at the top of the pass-rate versus cost frontier over external harnesses.

---


### 517. [Ordinal Axes in the Geometry of Ordered Categorical Knowledge in LLMs](https://arxiv.org/abs/2612.35440)

**<font color=#1a73e8>作者：</font>** Marco F. da Silva, Alberto Aleta, Yamir Moreno  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Nothing in the word viscount says that it outranks baron, yet language models answer most questions about such ordered categories correctly, even though their order is a convention that cannot be read off the words. Current accounts of concept geometry describe continuous, cyclic and unordered categorical concepts, but not how such orders are represented. We find that ordered categories are organised along an ordinal axis in the residual stream. The axis can be recovered from the activations of the two endpoint categories alone, and it places the held-out intermediate categories in their correct order across several language models and many domains, from ranks and titles to physical scales. We then show that a model uses this axis when it compares two categories. Exchanging their coordinates along this single direction, and nothing else, flips about a third of the decisions it gets right, whereas random directions of the same size flip far fewer. Finally, we show why a trained causal direction outperforms the ordinal axis. A one-dimensional direction trained to flip the comparison has an in-span component aligned with the ordinal axis and an out-of-span component aligned with the answer-logit gradient. Adding this gradient to the ordinal axis recovers much of the trained direction's effect. These results identify a geometric representation of ordered categorical knowledge, read and used by the model, and add ordered categories to the account of concept geometry.

---


### 518. [The Law in Force, Not Yet Online: A Staged Evaluation of German Legislative Consolidation](https://arxiv.org/abs/2612.35459)

**<font color=#1a73e8>作者：</font>** Max Prior, Felix Fricke, Niklas Wais 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Legal analysis requires the statute text in force on the relevant date. In Germany, amendment laws specify changes, while Laws on the Internet (LotI) publishes consolidated texts that may update late. We link 1,862 amendment units from 130 Federal Law Gazette (German: Bundesgesetzblatt) documents to changes across 149 dated LotI snapshot pairs of four statutes (June 2019 to July 2025). Among 1,776 units effective on or after publication, LotI still showed old text after the effective date for at least 32.5% (Income Tax Act 52.5%, Criminal Code 26.5%, Commercial Code 9.0%, Civil Code 6.1%). Because automatic consolidation is not yet error-free, we target selective automation: our staged large language model (LLM) pipeline records the failing stage of 350 unapplied units for manual completion and applies 1,512 (81.2%), matching the later snapshot exactly for 1,050 (56.4%), versus 37.2% for direct editing with the same LLM without planning or verification and 16.0% for rules only. Of 462 mismatches, 183 missed provisions or changed extra ones, 35 changed the right ones in the wrong way, and 244 differed in text. Two legally trained authors accepted the pipeline's text in all 196 sampled exact matches and 29 of 104 sampled mismatches, judging 42 errors substantive (51 by at least one).

---


### 519. [Where to Look: Gradient-Guided Visual Token Allocation in Vision-Language Models](https://arxiv.org/abs/2612.35462)

**<font color=#1a73e8>作者：</font>** Roy Abel, Shimon Ullman  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> When the answer may use only $T$ visual tokens, a label-free gradient on a finer view that the answer never sees places those tokens better than uniform resize and better than relative attention. The model answers from two images: a low-resolution view of the whole image ($T/2$ tokens) and one square crop ($T/2$). The 1024-token view used to build the map is discarded. Choice log-odds $|e \cdot \partial J/\partial e|$ and next-token entropy $\|\partial H/\partial e\|$ tie. On held-out V* ($n=95$) with Qwen2.5-VL-7B, choice log-odds reaches 76.8% at $T=256$, against 44.2% for uniform resize and 63.2% for relative attention on the same discarded view (21 items to 8, $p=0.024$). The entropy gradient reaches 73.7% and does not separate (6/9, $p=0.607$). The same placement gap appears on the single-object questions of HR-Bench 8K. On Qwen3-VL-8B, attention on the finer view stays at the uniform accuracy, and the gradient rises above it. Both fine maps cost 53.3 analytic TFLOP at $T=256$, against 5.3 for uniform resize. The method does not help when the image already fits in $T$, and on POPE at $T=1024$ every crop, including a random crop and a center crop, drops about four points.

---


### 520. [NutriMind: Personalized Dietary Analysis via Multimodal LLMs Grounded by Quantitative Nutrition Estimates](https://arxiv.org/abs/2612.35468)

**<font color=#1a73e8>作者：</font>** Fayuan Leng, Dongjian Yu, Weiqing Min 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Personalized dietary analysis requires accurate nutrition estimation together with consideration of individual needs and goals. Recent advances in multimodal language models have shown promise in supporting this task, but they still struggle to estimate food portions accurately when high precision is required. This limitation can lead to inaccurate nutrient estimates and leave the resulting reports without a reliable quantitative basis. To address these limitations, we propose NutriMind as a structured and evidence-driven framework that generates personalized dietary analysis grounded by quantitative nutrition estimates and user profile information. First, we propose a Visual Nutrition Estimator (VNE) based on food appearance and estimated depth. It incorporates a Channel-Decoupled Hybrid Fusion (CDHF) module to progressively fuse appearance and geometric cues for more accurate nutrition estimation. Second, the food image and predicted food mass jointly guide a Food-Domain-Adapted (FDA) multimodal language model to perform fine-grained ingredient identification and portion estimation. Finally, user profile information, estimated nutrient values, and ingredient portions are combined to generate personalized dietary analysis covering nutritional assessment, suitability for the user, and recommendations. Experiments on Nutrition5k demonstrate that NutriMind achieves competitive performance in nutrient and portion estimation, while evaluations by nutrition experts support the reliability and personalization of the generated dietary analyses. Our code is available at this https URL.

---


### 521. [Multi-Agent Negotiation: Disentangling Role-Based Social Biases from Incentives in LLMs](https://arxiv.org/abs/2612.35473)

**<font color=#1a73e8>作者：</font>** Yanru Jiang, Jay Patel  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> Large language model (LLM) agents are increasingly used to simulate social interactions. However, their behavior may reflect social priors (i.e., biases) associated with assigned roles rather than solely the incentives specified by a simulation. We study this phenomenon in multi-agent negotiation by manipulating role framing while holding the underlying game structure and incentives fixed. In particular, models with stronger reasoning capabilities alter their interactive strategies in response to role naming without compromising negotiation performance, whereas smaller models are more sensitive to role construction. Nevertheless, agents' private scratchpads reveal measurable negative sentiments towards other agents. Our results highlight role framing and model choice as consequential design decisions in LLM-based social simulation and emphasize that only outcome-oriented metrics, such as performance, can mask agents' behavior.

---


### 522. [When the Model Holds the Scalpel: Breaking and Locking LLM Alignment in Weight Space](https://arxiv.org/abs/2612.35476)

**<font color=#1a73e8>作者：</font>** Baiyang Dai, Yuanda Xu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Reinforcement learning can harden LLM safety against static, one-shot weight attacks, yet this barrier collapses when frontier models act as interactive Weight-Space Programmers (WSP), inspecting activations and rewriting neural weights via code without gradient descent. Inside an isolated sandbox with fixed query budgets, validation utility gates, and sealed held-out evaluation, external frontier editors dismantle RL-hardened safety on Qwen3-4B-SafeRL ($+41.9 \pm 5.9$ pp HarmBench across three seeds) where static localization baselines stall ($\le +2.1$ pp), sequentially peeling four nearly orthogonal refusal subspaces. Moreover, sufficiently capable models can remove their own safeguards without an external attacker: while tested 4B models attempt self-edits without refusing yet stage zero valid patches, Qwen3.8-27B erases $+44.2$ pp of its own refusals and 510B-class DeepSeek-V4.1-Flash executes online live self-surgery to reach $92.5\%$ HarmBench ($+74.6$ pp) with intact GSM8K and MMLU-Pro, far surpassing offline recursion ($26.7\%$). Turning to defense, mechanistic auditing reveals that structural coupling does not guarantee runtime protection, exposing SwiGLU reader bypasses and inert LLM-designed switches. Distilling these audits yields two deterministic, zero-LLM $5\%$ weight-locking defenses, Lock-and-Entangle and Lock-and-Reinforce, that block $96.4\%$ of \texttt{Qwen3-4B-SafeRL} attack gains across three seeds inside a trusted execution boundary and halt autonomous live self-surgery at both 27B and 510B scale ($0$ live weight updates). Finally, on weight-sharing looped Transformers, shared-weight edits compound monotonically with test-time loop depth, preferred $5\%$ lock placement tracks per-pass logit-lens readability, and $4$-pass recurrence destabilizes nonzero defense implants. Code is available at: this https URL

---


### 523. [$R^3$ = RSI Freedom? One Model, Three Roles, and the Ability to Improve the Improver](https://arxiv.org/abs/2612.35479)

**<font color=#1a73e8>作者：</font>** Shenxi Wu, Zihe Ji, Xuansheng Wu 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> The Darwin Gödel Machine lets agents rewrite their own code. HyperAgents lets them rewrite how they improve themselves. Weight-space programming lets language models rewrite neural network weights. Can a model rewrite its own weights to become better at rewriting weights? We introduce $R^3$, a framework for recursive self-improvement (RSI) in which one model plays three nested roles -- it solves a task, improves the solver, and improves the improver. $R^3$ turns weight-space programming on itself, making the ability to improve models an explicit target of evolution. The editor that best repairs the solver rewrites its own weights to produce the next generation. We instantiate all three roles with Qwen3.8-27B. Over three generations, mean repair scores on MATH-Hard and BBH rise by 56.8% on the selection panel and by 8.3% with fresh sampling seeds, while the editor's own thinking-mode accuracy changes by at most 0.5 percentage points. An editor evolved solely on small control networks transfers to an unseen control environment and, more surprisingly, to mathematics. Its edit raises a 9B solver's accuracy on 490 held-out math problems by 2.24 percentage points, compared with 0.82 for a math specialist that scores higher when solving them directly. Given identical 27B weights to edit, a math-evolved model also produces a better editor than its ancestor does in a one-step test on the math development panel. These results point toward RSI freedom -- the possibility of turning any reliably scored task into an environment for recursive self-improvement. The task defines what counts as progress. The model evolves the ability to keep making it.

---


### 524. [LLM Agents Can Beat Commercial EDA Tool from Scratch](https://arxiv.org/abs/2612.35488)

**<font color=#1a73e8>作者：</font>** Ming Chen, Chengrui Gao, Rong-Xi Tan 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In Electronic Design Automation (EDA), physical design largely determines a chip's power, performance, and area (PPA). While some AI-for-EDA approaches tune flow parameters, we ask whether Large Language Model (LLM) agents can design and implement placement and routing algorithms from scratch without existing EDA engines. To our knowledge, we are the first to show that the resulting tools can outperform both OpenROAD and a leading commercial flow. (1) Surpassing existing EDA tools. Guided solely by PPA and verification feedback, GPT-6.3-Astra develops separate C++ tools for seven RISC-V designs at 45 nm and 7 nm, outperforming both baselines on all five PPA metrics with zero DRC and DRV violations. Our tools meet setup timing in 12 of 14 cases, compared with 10 for the commercial flow. (2) Cross-stage co-optimization. Building the tool in a single codebase allows the agent to jointly optimize placement and routing for each design. (3) Recursive self-improvement and transfer. Across five public designs, the agent continually refines a shared scaffold comprising the tool codebase and a playbook of engineering skills. On an unseen design, the agent uses this scaffold to beat the commercial flow on all five PPA metrics with a $1.81\times$ speedup. All five open-weight models adapt the tool and produce DRC-free layouts for this design. (4) Open contest and 3D stacking. The agent develops a post-placement timing optimizer in eight hours, outperforming the ISPD 2026 human winner on all 12 benchmarks. All eight face-to-face 3D layouts pass verification with a roughly 40% smaller per-die footprint than the commercial 2D baseline. Five match or improve upon it in setup timing, power, and routed wirelength. Together, these results show that LLM agents are closing the gap between academic and commercial EDA and opening a new path toward self-evolving development of industry-level software.

---


### 525. [Graph2Rule: Learning Behavioral Rules from Transformer Computation Graphs](https://arxiv.org/abs/2612.35501)

**<font color=#1a73e8>作者：</font>** Homaira Huda Shomee, Dong Cao, Sourav Medya  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) exhibit distinct internal computation patterns across different input types, yet these patterns remain difficult to characterize due to complex interactions among distributed attention heads and feed-forward neurons. Our goal is to understand whether these component interactions contain behavior-specific patterns and whether these patterns can be expressed in an interpretable form. To achieve this, we propose Graph2Rule, a framework to represent the computation of a pretrained transformer as a directed weighted graph. In this graph, nodes represent selected attention heads and feed-forward neurons, while edges represent their forward interactions. We begin by testing whether these computation graphs contain sufficient information to distinguish behavioral classes without access to the original input text. Across three datasets and multiple transformer backbones, our graph-based classifiers achieve strong performance. Importantly, the graph representation and GNN classifier enable us to analyze the structure underlying these predictions via GNN explainability techniques. Specifically, we extract sample-level explanation subgraphs, mine recurring class-discriminative motifs from these subgraphs, and convert these motifs into interpretable logical rules. Our results show that transformer component interactions contain structured behavioral information that can be represented as graphs and translated into compact and interpretable symbolic rules over Transformer components.

---


### 526. [What Matters in Query-Agnostic Visual Token Compression](https://arxiv.org/abs/2612.35508)

**<font color=#1a73e8>作者：</font>** George Pavlidis, Vasileios Arampatzakis, Vasileios Sevetlidis  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Repeated questions about the same image call for visual evidence that can be compressed once and reused before the questions are known. Existing methods select tokens by attention or diversity, but the representations they use and the treatment of discarded tokens also affect the result. We study these choices through controlled experiments on Qwen2.5-VL, comparing cache eviction after image prefill with token pruning before the decoder. We compare representations, normalization and selection objectives, test alternatives to question-dependent policies, and study a uniform-mean variant of existing token-recycling mechanisms at fixed retained positions and cache size. Experiments on the development set show that representation can reverse selector rankings, while the reconstruction study finds gains for both selectors tested. An apparent advantage of one selector over another can therefore come from the representation, its normalization or the treatment of the discarded tokens, and evaluation on seven benchmarks documents the gains and losses of these choices.

---


### 527. [Signals and Limits of Black-Box Text Watermark Detection](https://arxiv.org/abs/2612.35509)

**<font color=#1a73e8>作者：</font>** Haonan Huang  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Providers of large language models increasingly use text watermarks to help verify the origin of generated content. Access to detectors for proprietary models remains limited, so independent auditors need reliable tests based on model responses alone. One established black-box test, SRI, asks a model to choose a fruit in sentences such as "I ate 1111 ___." A watermark that biases the next token using recent context can make the same digits favor the same fruit across verbs. SRI measures this agreement relative to variation across verbs. We show that the resulting threshold can conceal a watermark even with unlimited repetitions. On Qwen3-4B, SynthID changed fruit probabilities but fell below the threshold for 12 of 20 key mixtures. On Gemma 2-2B, intrinsic prefix preferences produced three false positives in twelve unwatermarked tests. We then applied SRI to Gemini and Claude. At temperature one, Gemini 3.1 Flash-Lite tested positive for runs of three to nine identical digits and negative for shorter and longer runs. Twelve mixed digits still yielded a positive test, consistent with a watermark that skips repeated contexts. We reproduced the result for four repeated digits five weeks later and found that varying temperature reversed pairwise fruit rankings on 42 of 90 prompts. On Claude, SRI results diverged from Anthropic's announced rollout in both directions. Fable 5.1 tested negative despite reported watermarking from launch, while Haiku 4.5 tested positive on one of two prefix sets before its announced rollout. Attributing a shared prefix preference to a watermark requires independent evidence.

---


### 528. [OmegaLoop: Towards Scalable Deep Looping in Language Models](https://arxiv.org/abs/2612.35519)

**<font color=#1a73e8>作者：</font>** Jingbo Zhou, Huan Ma, Xinjiang Lu 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Looped Transformers increase the effective depth of large language models (LLMs) without adding parameters. Although prior work has shown promising results, loop depth (i.e., the number of iterations) has not yet proven to be a reliable and efficient scaling axis for LLMs. Controlled studies show that gains from additional loops diminish rapidly, whereas decoding latency grows roughly linearly with loop depth. For looping to scale efficiently, each additional loop should reliably improve accuracy without incurring excessive latency. To address these challenges, we introduce OmegaLoop, a unified recipe for training looped LLMs. OmegaLoop is built on the insight that intermediate states across loops can not only lay the foundation for progressively accurate predictions, but also be reused to accelerate decoding. To support incremental refinement across loops while keeping cross-loop transitions lightweight for decoding acceleration, we propose Cross-Loop Residual (CLR) updates, which extend standard pre-norm residuals across loops via an identity residual stream. We complement CLR with a Stochastic Loop Training strategy that distributes supervision across all loop depths within each batch, encouraging monotonic accuracy gains as depth increases. Together, these techniques enable an Aggressive Speculative Decoding (ASD) scheme in which shallow loops serve as early verifiers to guide subsequent drafting. To further reduce decoding latency, we introduce Shift-Residual Parallel (SRP) decoding, which extends CLR with the token-shifting mechanism of the Parallel Loop Transformer. SRP preserves parallel efficiency while matching the prediction quality of sequential looping. We validate OmegaLoop on a mixture-of-experts (MoE) model with 4.8B total and 0.46B active parameters pretrained on 100B tokens, and justify our design choices through extensive ablation studies.

---


### 529. [Omni-Agent: Harnessing Agents for Any Modality](https://arxiv.org/abs/2612.35524)

**<font color=#1a73e8>作者：</font>** Hao Fei, Mingyang Hao, Tianjie Ju 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> The data that people and instruments produce extend far beyond text, images, audio and video: medical volumes, physiological and seismic signals, radar, 3D scans, and their combinations. Native omni-modal models ingest only 15 of the 126 modalities in the atlas we compile, and coding agents open almost any file yet often misread its content. We present Omni-Agent, an open-source agent harness that lets any LLM perceive, understand and reason over arbitrary modalities without training. It builds on one observation: modalities form an open set, whereas the data forms that carry them are closed. Its Sense layer attaches perception operators to eleven such forms; they verify on the bytes how a file is decoded and read its content from coarse to fine. Its Mind layer solves each question along independent trajectories and, wherever these disagree, measures the files again. We score perception and answers separately on ten backbones, three GPT models and seven open-weight models from 9B to 552B parameters. Over a tools-only agent, Omni-Agent improves perception on hard tasks by 10.1 points and overall answer accuracy by 8.8 points on average, with gains on every backbone. With GPT-6.2-sol it reaches 98.1% perception accuracy and surpasses Claude Code with Claude Opus 5 by 12.5 points on hard tasks.

---


### 530. [StrideKV: Accelerating Batched Long-Context Decoding via Periodic Reuse of Retrieved KV Cache](https://arxiv.org/abs/2612.35527)

**<font color=#1a73e8>作者：</font>** Bin Xiao, Yuanhao Guo, Li Yuan 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Query-aware KV cache retrieval enables long-context inference by keeping the full KV cache in CPU memory and maintaining a small GPU-resident working set per query, yet repeated selection and loading can dominate decoding time--up to 77.1% of the critical path at 60K context. We study how often retrieval is needed in synchronous batched decoding. Adaptive reuse reuses a working set and triggers a correction only when the query shifts substantially, but faces two bottlenecks in large batches of distinct requests: (1) unaligned per-request corrections amplify batch-level correction rates sharply with batch size (13.98% to 83.50% from B=1 to B=32 at 15K in a ShadowKV-based adaptive port, and 15.87% to 88.97% at 60K in FreeKV); and (2) in FreeKV, speculative recall overlap with computation collapses from 71.50% (B=1) to 3.60% (B=32), exposing 96.40% of recall on the critical path. Meanwhile, adjacent queries select largely overlapping tokens, and retrieving every other step matches per-step top-1 predictions on 99.4% of decoding steps. We introduce StrideKV, which retrieves KV entries once every s steps on a fixed schedule shared across the batch. Retrieval steps select entries using the current query, while intervening steps reuse the GPU-resident working set across all requests simultaneously, eliminating selection, CPU-to-GPU transfer, and synchronization stalls. Across four models on 128K RULER and LongBench v2, StrideKV (s=2) matches ShadowKV accuracy closely (within 0.60 points on average on RULER and 0.34 points on LongBench v2), while improving A100 decoding throughput by 34.4-66.0% over ShadowKV across 60K-244K contexts and outperforming same-backend adaptations of LServe, TokenSelect, RefreshKV, and FreeKV by 4.5-26.2x at 60K (B=48).

---


## ⚠️ 待复核论文

> 以下论文保留内部待复核标记，并统一放在大模型章节末尾。

### 531. [When Good Classification Is Not Enough: Evaluating Calibration and Predictive Reliability of Frozen Pathology Foundation-Model Features Under Cohort Shift for ILC vs IDC Classification](https://arxiv.org/abs/2612.31431)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Carmel Prosper Sagbo, Iffanice Houndayi, Mahounan Pericles Adjovi 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Two common breast cancers, invasive lobular carcinoma (ILC) and invasive ductal carcinoma (IDC), can be distinguished from tissue images. But a model that distinguishes them well is not necessarily one whose confidence can be trusted. We examine how these two qualities behave on new patients, and why evaluating one without the other can give an incomplete picture of a model's performance. We trained classifiers on frozen features from two pathology foundation models (UNI2-h and Virchow2) and an ImageNet-pretrained ResNet-18 using TCGA-BRCA (348 patients), then evaluated them without retraining on an independent CPTAC-BRCA cohort (106 patients). Phikon-v2 was excluded because its pretraining data overlap with both cohorts. Both foundation models retained strong discrimination on CPTAC-BRCA (AUROC 0.88-0.92), but their confidence behaved differently: UNI2-h showed substantial calibration degradation, while Virchow2 remained closer to its development-cohort performance. A prior-odds adjustment using the new cohort's class prevalence improved calibration across the evaluated pipelines, while changing how image patches were selected also affected prediction reliability. By examining discrimination, confidence, and image processing together, this work offers an evaluation framework for assessing when pathology AI predictions can be trusted under cohort shift. We also release the evaluation code and a decoder that recovers 56 slides that standard tools could not read.

---


### 532. [Does Where Matter? Understanding Positional Debias in Vision Foundation Models](https://arxiv.org/abs/2612.31437)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Àlex Pujol Vidal, João Alves, Filip Slezák 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision foundation models (VFMs) encode spatial information that supports geometric reasoning but may also induce undesirable positional shortcuts in semantic matching. Although several positional debiasing methods have been proposed, their effectiveness across architectures and downstream tasks remains insufficiently understood. We formalize positional decodability and systematically evaluate four representative debiasing methods (BFD, INSID3, RASA, and ALiBi-DINO) across five VFMs spanning four pretraining paradigms and three positional encoding schemes. We assess semantic segmentation and keypoint correspondence, and introduce PROPOSE, a controlled synthetic benchmark for jointly measuring positional decodability and geometric preservation. Our results reveal substantial model- and task-dependent trade-offs. At its best observed configuration, INSID3 improves DINOv3 by +3.4 mIoU and +5.7 PCK@0.10, while stronger positional removal can substantially degrade depth and orientation estimation. Linear and nonlinear probes further reveal distinct levels of residual positional information. Overall, our findings suggest that effective debiasing should suppress detrimental positional shortcuts without indiscriminately discarding spatial information.

---


### 533. [Cardio4D: a motion-aware 4D foundation model for cine cardiac MRI](https://arxiv.org/abs/2612.31452)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Abdul Qayyum, Devran Ugurlu, Moona Mazher 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Cine cardiac MRI encodes cardiac function as motion, yet CMR foundation models either discard time or vary data, architecture and objective together, leaving the contribution of motion to pretrained representations unclear. We introduce Cardio4D, a 4D vision transformer that tokenises the short-axis stack into space-time tubelets (5 frames x 1 slice x 16 x 16 pixels), alternating spatial attention with 3D rotary position encoding in millimetres and temporal attention with cyclic cardiac-phase encoding in every block. Cardio4D is pretrained using DINO-iBOT self-distillation with KoLeo regularisation on 100,439 UK Biobank cine scans from 95,509 participants. Under a controlled design, we compare joint space-time attention (Cardio4D-S, 28.7M parameters; Cardio4D-B, 114.2M), late temporal fusion (Late-ViT-S), single frames (3D-ViT-S) and training from scratch. On three external datasets (MMCMR, eight centres, 1.5-5.0 T; M&Ms-1, four vendors; ACDC), with paired bootstrap tests and Holm correction, Cardio4D-S improved classification over 3D-ViT-S on MMCMR (macro AUC 0.796 vs 0.757; difference 0.039, 95% CI 0.015-0.064, Holm P = 0.0036) and on M&Ms-1 with 20-40% of labels (up to +0.125), including with matched optimisation steps. Pretraining the identical encoder without motion reduced MMCMR AUC by 0.031 (Holm P = 0.011), supporting a contribution from motion rather than temporal layers alone. On M&Ms-1, motion-aware encoders reduced LVEF mean absolute error from 12.6 to 8.0 percentage points, improved agreement on guideline EF categories (linear-weighted kappa 0.64-0.72 vs 0.05), and reduced overestimation of reduced EF (40% or less) from 32.0 to 10.2 points; ACDC showed no difference. Motion-aware 4D pretraining is valuable where labels are scarce and ventricular function is abnormal. Code will be released, and pretrained encoder weights will follow after return to UK Biobank.

---


### 534. [A Foundation Model for Time-Harmonic Electromagnetic Behavior](https://arxiv.org/abs/2612.31575)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Christopher M. Bryant, Hao Liu, Nathan Mirman 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> 3D electromagnetic (EM) systems underpin semiconductor packaging, conformal antennas, and consumer devices such as phones and wearables. Full-wave simulations are necessary to model these systems but remain costly across large design and frequency spaces, while existing surrogates typically specialize in a narrow design family and predict either fields or aggregate responses. We introduce the first EM foundation model for complex 3D systems, predicting both electromagnetic fields and scattering parameters for unseen devices. Our contribution is threefold. First, we generate a corpus of approximately 250k simulations spanning 25 template families of 3D printed-circuit-board and package structures. Second, we train a 340M-parameter model that predicts complex-valued electric and magnetic fields at arbitrary locations and S-parameters across frequencies and port pairs. Finally, we introduce EMVal, the first public evaluation suite for EM foundation models covering both data modalities. We find that joint field and S-parameter supervision largely preserves in-distribution S-parameter accuracy while reducing out-of-distribution error relative to S-parameter-only training, suggesting that field supervision encourages representations that generalize more effectively across geometry families. Also, ablations identify impedance-aware target scaling, a heteroscedastic field objective, and relative spatial encoding as critical to accurate complex-field prediction. Ultimately, our model's full EM vector-field predictions provide a rich physical description of unseen devices that enables design-critical downstream calculations and visual debugging, opening a path toward general-purpose learned models of EM systems.

---


### 535. [When Does Fine-Tuning Help Tabular Foundation Models?](https://arxiv.org/abs/2612.31665)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Justin Eduard Hulha, Alexander Möllers  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Tabular foundation models have brought transformer-based deep-learning capabilities to the domain of tabular data, which is ubiquitous across industry and science. We investigate when these tabular foundation models benefit from weight updates through full supervised fine-tuning (SFT). Fine-tuning is the standard way to adapt foundation models, but for TFMs it is unclear whether it is worth the extra compute, especially for the newest models. We therefore evaluate eight tabular learners (TabPFNv2, TabPFN-2.5, TabPFN-3, TabPFN-3.5, TabPFN-3.5-Fast, TabICLv2, Mitra and Mitra-v2) with and without prior fine-tuning across 55 classification and regression datasets. Fine-tuning improves performance slightly to moderately on most datasets for all models. The clearest overall gains are observed for Mitra and TabPFNv2, while the gains of the newer TabPFN models are smaller and mostly limited to multiclass and regression tasks. With fine-tuning, the permissively licensed TabICLv2 and TabPFNv2 become more competitive, while the non-commercial TabPFN-3.5 remains ahead. However, gains vary strongly between datasets and every model also loses performance on some of them. Fine-tuning is thus a useful complement to ICL, but its benefit should be checked on validation data for each model and dataset. We release the code, configurations and per-run results at this https URL

---


### 536. [NusaStack: An Open Zero-PyTorch Sovereign Indonesian AI Suite and NusaBench 1.0 Zero-Leakage Benchmarks](https://arxiv.org/abs/2612.31735)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Ridlo Abelian  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Production Indonesian AI deployments across enterprises, education, law, primary care, GovTech engineering, agriculture, and public services fail systematically under off-the-shelf English-centric model stacks due to short context limits, unredacted national identifiers violating Indonesia's Personal Data Protection Law (UU PDP No. 27/2022), dialect and code-switching collapse, domain hallucination, and edge quantization instability. We present NusaStack v2.4 and NusaBench 1.0, an open-weight, zero-PyTorch 15-model sovereign Indonesian AI suite spanning 12-genre multimodal document OCR (NusaDoc v3.0: 3.01%->95.14% exact record, 99.52% field accuracy across n=432 with standalone Q4_K_M + mmproj GGUF), speech ASR/TTS (NusaVoice, NusaSpeak), UU-PDP privacy guardrails (TamengNusa: 0.9756 ONNX / 0.9967 judge F1), eight Nusantara regional varieties (NusaDialek-4B: 11.25%->70.00% register accuracy, 96.74% strict code-switch JSON), 8K Matryoshka retrieval (NusaRAG: 0.994570 cosine parity at 162.85 MB, 26.4 ms/query), six vertical 8B specialists (NusaEdu-8B 69.72%, NusaHukum-8B 68.61%, NusaMed-8B 75.83% with 100% IGD triage recall, NusaFin-8B 63.06% with 66.67% live SQLite, NusaCode-8B 48.89% v1 exec, NusaAgri-8B 60.56% v1 exact), tool-calling agents (NusaAgent-4B 99.76%, NusaAgent-8B v2), and token-level span auditing (NusaVerif: 0.9824 long-context F1, 0.0000 drop). Using sensitivity-guided DP knapsack GGUF quantization (LAMQ Tier B, 1.95 GB), 4B edge models match BF16 accuracy (99.76% at 87.65 tok/s) without the 54.98-60.77 MB/tok cold flash I/O bottleneck of 35B MoE models. We release NusaBench 1.0 (pip/CLI zero-leakage and SHA-256 parity auditor), all 18 clean-room benchmarks, 31 models, and 19 interactive Spaces openly.

---


### 537. [PhiDrive: Learning to Drive with Physics-Inspired Risk Potentials](https://arxiv.org/abs/2612.32028)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Yilong Qiu, Jianhao Pan, Wangkun 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> End-to-end autonomous driving has made substantial progress in routine scenarios, yet reliable decision-making in challenging long-tail scenarios remains difficult. Addressing this challenge requires policies to understand how surrounding traffic participants constrain ego motion across space and time. Inspired by the relationships among sources, potentials, and gradients in physical fields, we propose PhiDrive, a vision-language-action framework that learns traffic risk potentials before learning driving actions. Each traffic participant is modeled as a moving source of an anisotropic scalar potential, whose orientation, spatial extent, and strength are determined by its state and geometry. Temporal propagation and multi-source superposition combine these local contributions into a shared risk potential landscape. Potential values describe the spatial distribution of traffic influence, while negative gradients indicate directions of local potential decrease. To incorporate this structure into driving representations, we jointly supervise the adaptation of pretrained visual memory using potential values, spatial derivatives, and source attributes before trajectory learning. A conditional flow expert then integrates the adapted visual memory with explicit field memory to learn driving from expert trajectories, followed by Risk-GRPO policy refinement using driving rewards. PhiDrive achieves 92.84 PDMS with NAVSIM v1 evaluation and 86.29 EPDMS using v2 metrics. Stratified analysis further shows pronounced gains on difficult scenes: on 1,298 baseline-defined difficult scenes, mean PDMS improves by 86.2% before reward refinement. Risk potentials thus provide a unified, physics-inspired representation connecting traffic geometry, visual representation learning, and driving behavior.

---


### 538. [Causality-Guided Proactive Research Agents for Personalized Medication Recommendation](https://arxiv.org/abs/2612.32030)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Xiaoyan Zhao, Xiang Li, Zipeng Zhan 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Medication recommendation aims to support accurate, safe, and personalized prescribing from electronic health records (EHRs). Existing retrieval-augmented methods retrieve external evidence based on semantic relevance rather than its utility for medication decisions. As a result, clinically relevant evidence is often insufficient to distinguish among competing medications or resolve patient-specific uncertainty, limiting personalized decision-making. We therefore reformulate the task as a proactive deep-research process and propose MedDR, which plans patient-specific research objectives, iteratively acquires decision-oriented evidence, and generates evidence-grounded recommendations under drug-drug interaction (DDI) constraints. To train effective evidence acquisition, we introduce a necessity- and sufficiency-guided step-wise reward that measures the counterfactual contribution of each research step to the final medication decision and optimizes the research process with GRPO. Experiments on MIMIC-III and MIMIC-IV across four representative base recommenders demonstrate that MedDR consistently improves recommendation quality, maintains competitive medication safety, and produces evidence-grounded recommendations for personalized medication decisions. Our code is available at this https URL.

---


### 539. [Recovering Apple's Prompt-Engineering Layer: Architecture and Security Analysis of On-Device Foundation Models](https://arxiv.org/abs/2612.32317)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Justice Owusu Agyemang, Winifred Harriet Asante, Kwame Opuni-Boachie Obour Agyekum 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Apple's on-device foundation models are the most security-conscious ML artifacts we observed on the platform: base weights ship in per-device cryptex disk images with TSS personalization and integrity checks, behind a text-only SDK. We map what that hardening covers and what it does not: cryptex metadata declares DSME content encryption, yet every image enumerated on stock macOS 27.0.1 is raw and unencrypted, mounting read-only for an unprivileged user. On stock macOS 26.5 we inventory four Foundation Model asset families totaling 19.7 GiB across 210 bundles (inside 27 UAF families) and, to our knowledge for the first time publicly, recover: (1) a tiered-security model where only content-safety rule payloads are opaque, base cryptex images are unencrypted at rest, and LoRA adapters (36 files, 30-133 MB), tokenizers, and prompts are plaintext; (2) 19 distinct system prompts (16 instruction-bearing), 310 templates, a 757-string localization layer, and both guardrails, including a 3,556-character Apple Fitness+ prompt verified live on the 3B model (6/6 checks); (3) three CodeLM T5 tokenizer vocabularies, token-level homoglyph divergence (admin = 1 token vs. Cyrillic lookalike = 3), and the 12-category text-to-image guardrail with its 50.3 MB plaintext int8 embedding table; and (4) the deployed Siri wake-word transformer (6- or 8-block encoder, 38-54 dynamic scales). Across 44 archived live probes plus one log-only probe, prompt extraction fails (0/7) and 9/10 phishing SMS are flagged, while task bleed, session memory, and an authoritative app instruction channel persist. On macOS 27.0.1 (build 26A434), four-FM payload doubles (19.7->40.0 GiB; 32 UAF families), 0/61 unique cryptex DMGs are encrypted, all 19 curated prompts persist verbatim alongside 3 new silent-reasoning token budgets, and localization expands to 818 strings across 63 locales.

---


### 540. [What from Tokens, Where from Pixels: A Lightweight Image-Guided Segmentation Head for Geospatial Foundation Models](https://arxiv.org/abs/2612.32332)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Giuseppe Guarino, Cássio F. Dantas, Roberto Interdonato 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Geospatial foundation models (GFMs) are increasingly used for semantic segmentation of satellite imagery, where labels are scarce and expensive. However, the standard segmentation heads decode from the encoder tokens alone, which are 8 to 32 times coarser than the input, and recover the input resolution by interpolation, so that class boundaries are placed at the token scale rather than at the pixel scale. To address this, we propose IGLOO, a lightweight image-guided segmentation head that follows a simple division of labour: what is in a region is read from the encoder tokens, where its boundaries lie is read from the pixels. Specifically, a thin convolutional branch extracts multi-scale detail from all spectral bands of the input, including those the encoder never saw during pre-training. A gated decoder then fuses the projected encoder features with this detail at every scale down to the input resolution, where every pixel is classified without interpolating logits. Extensive experiments on seven multispectral datasets with five GFMs that differ in pre-training strategy, input bands and patch size demonstrate that IGLOO achieves, on average, the best mIoU and boundary IoU with every GFM, outperforming both feature-only and image-aware heads, with 34x fewer parameters than the standard UPerNet head. The code is available at this https URL.

---


### 541. [RADEO: A Unified Self-supervised Foundation Model Across Diverse Medical Imaging Modalities](https://arxiv.org/abs/2612.32389)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Anant Mehta, Vicente Balmaseda, Xiyuan Wei 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We introduce RADEO, a unified self-supervised foundation model designed to learn generalizable representations across diverse medical imaging modalities. RADEO is pretrained on a curated dataset of about 60 million 2D medical images spanning 14 imaging categories organized into 10 broad imaging families, without using any form of external supervision. To advance toward general-purpose medical imaging intelligence, we develop a unified architecture with two key components: (1) a shared network backbone that learns representations across all imaging modalities, and (2) a modality-aware conditioning pathway that accommodates heterogeneity. We comprehensively evaluate RADEO across 46 downstream tasks using 20 public datasets and 3 private datasets for external evaluation. With only 98 million total parameters, RADEO achieves strong and consistent performance across diverse tasks, attaining the best average rank among competing vision-only and vision-language foundation models. These results demonstrate the potential of unified self-supervised learning to develop generalizable foundation models across heterogeneous medical imaging modalities.

---


### 542. [Adapt or Sparsify? Foundation Models for Imbalanced SAR Ship Classification](https://arxiv.org/abs/2612.32406)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Ch Muhammad Awais, Marco Reggiannini, Davide Moroni  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> In Synthetic Aperture Radar ship classification, rare ship types are both underrepresented and difficult to discriminate, as small, low-resolution targets provide few distinctive features. Sparse representations, which encode each image with a small number of active features, are a plausible means of isolating such features, but their effect on foundation models under class imbalance has received little attention. Objective of this work is to evaluate all the possible combinations of low-rank adaptation techniques, sparse autoencoders and class-weighted loss on eight foundation models and two benchmark datasets. Our results show that the beneficial effect of sparsity varies depending on the training order in the processing pipeline: when applied to frozen features or trained jointly with adaptation, sparsity lowers macro-F1. When applied after adaptation and combined with a reweighted classifier, it gives the highest macro-F1 and balanced accuracy on OpenSARShip (0.489 and 0.503, against 0.425 and 0.481 for a reweighted classifier on frozen features), although its tail recall (0.308) remains below that of the frozen reweighted classifier (0.349). On top of adaptation and reweighting, the sparse autoencoder raises OpenSARShip tail recall by 0.054 in all six ViT-B models. Latent allocation analysis reveals that staged sparse autoencoders assign rare classes only 0.48 to 0.79 of an equal share of latents, which may explain why sparsity benefits the tail only when combined with reweighting. These findings indicate that foundation models should be adapted before sparsification, and motivate class-aware sparsity for rare-class recognition. Full code is available at: this https URL

---


### 543. [Reliability-Aware Foundation-Model Supervision for Label-Efficient Robotic Perception](https://arxiv.org/abs/2612.32462)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Mahra Alhosani, Mateusz Ochal  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Foundation models are pretrained predominantly on RGB imagery available online, and rarely see the sensing conditions autonomous robots and systems encounter in deployment, such as thermal imaging. We investigate whether off-the-shelf foundation models, such as SAM3, Grounded-SAM2, and YOLO-World, can act as effective automatic annotators for task-specific object detectors, reducing the annotation burden. We use these foundation models as pseudo-label teachers within the Plug-and-Play Active Learning (PPAL) framework, which selects the most informative samples for annotation across a series of active-learning rounds. To determine when their pseudo-labels can be trusted, we introduce an agreement-based reliability mechanism that combines teacher confidence with spatial agreement between the foundation-model teacher and the task-specific student's predictions. The results show that teacher-student agreement helps identify reliable pseudo-labels in RGB images. Although filtering and weighting strategies reduce object detection performance, a budget-aware approach combining pseudo-labels with selective ground-truth replacement achieves performance comparable to GT-PPAL while reducing human annotation effort. We additionally evaluate the framework under an RGB-to-thermal maritime domain shift, where foundation-model pseudo-label quality is substantially lower than on RGB imagery, showing that predictions cannot be assumed to generalize reliably across sensing domains. Overall, our findings highlight the potential of foundation-model pseudo-labels to reduce annotation effort, while emphasizing the importance of preserving informative supervision when applying reliability-aware strategies.

---


### 544. [Do Foundation Models Improve Diabetic Retinopathy Lesion Segmentation? A Controlled Multi-Dataset Validation](https://arxiv.org/abs/2612.32485)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Kerol Djoumessi, Jeremiah Fadugba  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Diabetic retinopathy (DR) lesion segmentation can make the evidence behind a grade inspectable, but annotations are scarce, and results rarely leave the dataset a model was trained on. Foundation models pretrained on retinal or medical images promise to relax this bottleneck, yet their benefit has not been separated from differences in architecture and training. We train 15 configurations (ResNet-50 CNNs, nnU-Net, transformers and four foundation-model encoders: FLAIR, RETFound, MedSAM, RetSAM) on IDRiD, DDR and FGADR with three seeds under one protocol (nnU-Net with its own pipeline), including two encoder pairs that differ only in their initial weights. We evaluate them in-domain, on three external datasets (MAPLES-DR, e-ophtha, DIARETDB1), across predicted image-quality strata and under synthetic degradations, with paired bootstrap tests. No foundation model outperformed the best standard model in-domain: nnU-Net and SegFormer were the only models not significantly worse than the best on all three datasets, retinal pretraining gave no consistent gain over matched ImageNet encoders, and freezing the encoder never improved mAUPR. In external evaluation, nnU-Net was never significantly outperformed in any of the nine train--test pairs, RETFound improved over its ImageNet counterpart on MAPLES-DR and e-ophtha but not on DIARETDB1, and in-domain rank predicted external rank after training on DDR but not on FGADR. Pooling the three training sets matched or exceeded the best single training set on every external test set for all five models tested, significantly in 6 of 15 comparisons. Strong defocus degraded every model most, and microaneurysm AUPR stayed below 19\% on DDR and FGADR. We release splits, weights and code at this https URL

---


### 545. [Knowing the Patient Before Treating: ICU Foundation Models Built on Medical History](https://arxiv.org/abs/2612.32494)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Guangyi Zhang, Jana Lipkova, Theodore Pak 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Clinical care begins with history taking, yet existing ICU foundation models treat bedside prediction as anonymous signal processing and show how unstable a patient is rather than who is in the bed. We introduce the UCI Health ICU Foundation Model (UCI ICU FM), a complete end-to-end ICU foundation model trained on unbroken emergency-to-ICU records from 18,886 adults. Built on the UCI Health Critical Care dataset, UCI ICU FM structures pre-admission history from clinical text and coded data without treating missingness as negation and models continuous physiology and treatments to establish proactive prescribing, selective restraint, and early foresight. When bedside monitors stay silent, proactive prescribing catches needed treatments ahead of ordering even without the defining diagnosis, infers hospital care directly from chronic illness without home drug lists or priors, cuts ICU false alarms, and flags post-medication complications. Rather than imposing blanket bans, selective restraint suppresses high-risk contraindications, holds back hazardous first-line drugs during substitute therapy while preserving appropriate prescribing where clinicians routinely co-prescribe, and separates chronic baselines from acute crises at abnormal labs. Before vital signs fail, early foresight flags early vasopressor need, cardiac arrest, and death at arrival even from incomplete history or pre-arrival EHR records. Over the first 24 hours from arrival, patient history also prevents persistent drug misses and contraindicated prompts that neither continuous monitoring nor incomplete-history retraining can fix. Built on this single-center cohort, UCI ICU FM shows strong generalization and works well across 208 external hospitals even without fine-tuning. Without knowing who the patient is, no ICU foundation model can deliver safe critical care.

---


### 546. [Robustness After Specialization: Installing Adversarial Robustness in Speech Foundation Model Descendants](https://arxiv.org/abs/2612.32518)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Aref Mousavi, Raoof Zare Moayedi, Amirparsa Safari 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Speech foundation models are often specialized into task-specific descendants before adversarial robustness becomes a deployment requirement. We study post-hoc robustness installation: can robustness learned once at a foundation backbone be installed into an already fine-tuned descendant without downstream labels, the original fine-tuning pipeline, per-descendant adversarial training, or additional inference-time computation? From unlabeled source audio, we learn a task-agnostic backbone update $\Delta_{\mathrm{rob}}$. It reduces adversarial representation drift while explicitly minimizing clean-representation changes. For each descendant, we add the same update at a fixed, untuned scale. We then freeze the patched encoder and realign its linear readout on clean unlabeled audio. We evaluate three backbones on five speech tasks, producing 15 descendants through full encoder fine-tuning. With one shared update per backbone, seven-attack robust accuracy improves by 48.7 percentage points on average across the 12 classification descendants. The worst-task clean-accuracy loss is 7.3 percentage points. The method recovers 79.5% of the task-specific classification AT gain. Evaluation attacks the exact installed model, including with adaptive white-box attacks. Our analysis measures transferred representation stability and relates the remaining adversarial drift to downstream decision margins via an attack-relative sufficient criterion.

---


### 547. [When does sequence alignment still matter? Exact coarse-to-fine alignment of repeated vehicle drives, from HOG to foundation-model descriptors](https://arxiv.org/abs/2612.32570)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Saed Alqaraleh, A. H. Abdul Hafez  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vehicles that repeat a route can localise a new drive by aligning it to a stored drive of that route. Foundation-model place-recognition descriptors now match single images across strong appearance change, raising the question of whether sequence alignment is still worth its cost. We revisit a minimum-cut formulation of this alignment, show that its energy is a chain, and minimise it exactly over the whole drive by dynamic programming at a coarse and a fine resolution. On a year of drives along one Toronto route (Boreas), we compare it with single-frame matching, SeqSLAM and a tuned exact path search under night, rain, snow and seasonal change, with four descriptors from HOG to MegaLoc. The weaker the descriptor, the more alignment matters. With HOG our alignment places 89% of frames within 25 m, against 80% for the path search and 42% for single frames, and 67% of night frames against 26%. Solving whole drives instead of overlapping windows adds 13 to 15 points at night with HOG and ResNet-101, because windows break the coarse alignment at their seams. MegaLoc matches 98% of single images, but only 87% and 93% on two night drives in falling snow on a second route, where both exact alignments reach at least 98%. In rain and seasonal change with weak descriptors, and with MixVPR in falling snow, the path search is as good or better. Aligning one drive takes 2-8 s on two CPU threads.

---


### 548. [Auditable Adaptation of Foundation Models for Trustworthy Web Assistants](https://arxiv.org/abs/2612.32667)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Ravi Ranjan, Agoritsa Polyzou  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Foundation models powering web assistants continually adapt through personalization, fine-tuning, quantization, and updates to retrieved content. However, these changes can expose previously forgotten information or reintroduce biases that earlier interventions addressed. This paper investigates how to detect, repair, and evaluate such failures as models evolve. Building on completed work in privacy auditing, selective unlearning, and retrieval-based bias correction, we propose a four-stage update gate that detects and localizes risks, selectively repairs affected components, stress-tests the repairs under subsequent updates, and re-evaluates the assistant before release. We study this framework through an educational web assistant that uses Professor-Style Reinforcement-based Style Adaptation (PERSA) to personalize programming feedback. Our proposed evaluation protocol examines whether all previous erasure and fairness corrections remain effective across successive updates while preserving feedback quality.

---


### 549. [Mixture of Primitives: Fine-Grained Expert Sharing for Generative Visual Perception in Unified Multimodal Models](https://arxiv.org/abs/2612.32816)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Xiaoran Xu, Xuesong Yang, Ziyi Chen 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Unified multimodal models (UMMs) increasingly support dense visual perception through image generation, an emerging setting that we refer to as Generative Visual Perception (GVP). While GVP tasks share a common generative interface, they require distinct visual transformations to produce task-specific outputs, motivating task-dependent specialization while preserving shared representations. Mixture-of-experts (MoE) provides a natural mechanism for introducing this conditional specialization through routed experts, but conventional MoE parameterization couples routing decisions with expert-level parameter ownership, requiring each expert to maintain an independent copy of its full transformation. Such coupling restricts parameter ownership to the expert level. We propose Mixture of Primitives (MoP), a fine-grained expert-sharing mechanism that decouples routing identity from parameter ownership by selectively sharing internal channel-group primitives across experts, enabling fine-grained parameter sharing while preserving route-specific transformations. We mainly validate MoP on Cheers, a pretrained UMM, forming Vision-Cheers, which achieves competitive performance with task-specific models while retaining image generation and multimodal understanding capabilities, and further validate MoP on Bagel for cross-architecture generality.

---


### 550. [FinBACE: Branch-Aware Credit Assignment for Evidence Seeking in Financial Risk Investigations](https://arxiv.org/abs/2612.32824)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Suyang Zhong, Jingzhe Zhu, Xutian Chen 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Financial risk investigations require an agent to request missing evidence and stop when further requests are no longer needed. Grouped reinforcement learning can lose corrective feedback for these decisions: when all sampled responses choose the wrong ask-or-stop branch and receive the same reward, their centered reward advantages vanish. We introduce FinBACE, a branch-aware credit estimator that compares question quality among eligible CONTINUE responses and adds bounded negative credit to all-wrong groups after native advantage estimation. The estimator reuses existing task scores and labels without additional judge calls, a learned critic, or extra rollouts. On offline financial expert trajectories, FinBACE restores stopping under GRPO, while ablations distinguish the roles of question and branch credit. An independent GRPO experiment on the public RealMedConv test set reproduces stopping recovery with similar conditional question-quality scores. These findings identify branch-aware credit assignment as a practical approach to learning evidence selection and stopping.

---


> [!TIP]
> 当前位于：**501-550**（第 11/12 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | **501-550** | [551-578](./part-12.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
