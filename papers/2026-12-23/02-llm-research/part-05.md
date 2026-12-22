# 🧠 大模型相关研究 | 2026年12月23日

> 本类共 **578** 篇论文：已确认 **530** 篇，待复核 **48** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**201-250**（第 5/12 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | **201-250** | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-578](./part-12.md)

---

### 201. [Mind the Space: Benchmarking Spatial State Evolution in Video World Models](https://arxiv.org/abs/2612.32905)

**<font color=#1a73e8>作者：</font>** Xinyun Liu, Mingyang Wu, Yi Nian 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A generated video can depict the requested action while failing to realize its spatial consequences. We introduce MTS-Bench (Mind the Space Benchmark), which evaluates this distinction through interventions whose task-supported spatial consequences are not fully narrated in the prompt. Its 337 curated cases pair image-to-video (I2V) and text-to-video (T2V) formulations across scene, view, and coupled motion. Case-specific rubrics assess initial-state fidelity, instruction execution, consequence prediction, temporal consistency, and endpoint completion. We evaluate nine I2V and eight T2V generators on a fixed 150-case subset, using a VLM scorer audited against blinded human ratings and selectively calibrated by dimension. The highest-scoring generator obtains 80.2 on instruction following and 56.2 on consequence prediction in I2V; the corresponding T2V scores are 77.2 and 62.4 (out of 100). Matched qualitative examples expose action without the required spatial change, while dimension profiles distinguish generators with similar aggregate scores. Evaluator analysis further shows that strong agreement with aggregate rankings can coexist with weak discrimination between videos. MTS-Bench makes intervention-induced spatial evolution an explicit, diagnosable evaluation target for video world models. We release all the code and results at this https URL.

---


### 202. [PeerCoT: Structured Multi-Agent Chain-of-Thought Collaboration for Error Localization in LLM Reasoning](https://arxiv.org/abs/2612.32906)

**<font color=#1a73e8>作者：</font>** Isha Chaturvedi, Rhys Llewellyn-Jones, Sage Rain Schaffer  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> Large Language Model (LLM) agents exhibit emergent reasoning abilities through debate, critique, and self-reflection. However, most multi-agent systems only exchange final outputs between agents, which limits transparency and hinders the ability to diagnose and improve reasoning processes. PeerCoT introduces a structured and symmetric Chain-of-Thought (CoT) exchange protocol. In this system, peer agents transparently share reasoning traces, provide labeled critiques, and perform minimal-edit revisions before aggregation. This structure enables explicit measurement of process-level error-type identification, called Error Localization Success (ELS), within an agent's reasoning. We introduce and release AQUA-RAT-Corrupted and GSM8K-Corrupted, structured benchmarks synthetically designed to evaluate error localization and correction in multi-agent reasoning. PeerCoT achieves 64.1% accuracy in AQUA-RAT-Corrupted and 53.15% in GSM8K-Corrupted. PeerCoT maintains competitive accuracy and transparency compared to the baseline models while providing explicit error taxonomy, critique, and ELS. Beyond outcome-level performance, the structured critique protocol corrects 30.43% of initially incorrect solutions in merged outputs. By aligning cooperative critique with fine-grained reasoning supervision, PeerCoT introduces explicit error identification in collaborative reasoning.

---


### 203. [GeoSkill: Benchmarking and Evolving Domain Skills for Remote-Sensing Multimodal Agents](https://arxiv.org/abs/2612.32926)

**<font color=#1a73e8>作者：</font>** Fengxiang Wang, Yueying Li, Mingshuo Chen 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Ultra-high-resolution (UHR) remote-sensing interpretation requires coordinating local visual inspection and broader spatial analysis under task-specific constraints. Domain skills encode these procedures as reusable guidance, but whether agents find and carry out such guidance on UHR tasks remains unclear. We introduce GeoSkillBench, with 1,385 questions across 13 UHR tasks, a skill directory mixing 27 expert documents with 87 distractors, reference annotations of each question's relevant procedures, and a shared geospatial tool environment. We compare agents without skills, with autonomous access to the directory, and with self-generated plans. GPT-5.6-Terra reads a full skill document on 91.12% of questions, whereas the two Qwen models do so on at most 4.91%, so access does not imply use. Paired trajectories show that guidance does not ensure execution: agents lose spatial scope, leave joint constraints unresolved, and miss temporal correspondence. Skill access raises task-averaged accuracy by only 0.51 to 2.19 points, as corrections are largely offset by regressions on other questions. These failures and regressions motivate GeoSkillAgent, which extracts procedural corrections from failed trajectories and adopts individual and merged library updates only when they improve validation accuracy without lowering held-out stability, keeping model parameters fixed. With GPT-5.6-Terra, it raises task-averaged accuracy from 44.09% to 46.53% and improves nine of the 13 tasks.

---


### 204. [Exposure-Gated Logit Standardization for Non-IID Test-Time Adaptation of Vision-Language Models](https://arxiv.org/abs/2612.32927)

**<font color=#1a73e8>作者：</font>** Quanrui Feng  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Online logit standardization (LAST) stabilizes test-time adaptation (TTA) by normalizing each class's logits with an exponential moving average (EMA). It works well on supervised classifiers whose logits sit near zero. On vision-language models such as CLIP, however, it breaks down when test streams are non-i.i.d. We trace this failure to two causes. First, CLIP's cosine-similarity logits are large and positive (about 21-29), so LAST's (0,1) initialization leaves a large offset at startup. Second, when one class arrives in a burst, the moving average follows that class upward and suppresses it. Yet the model's own softmax already shows how little background evidence such a batch holds. We propose Exposure-Gated Logit Standardization, which lets this evidence control the update. RA-LAST slows the update of a class when its background exposure is low and shrinks its statistics toward a global reference. PI-LAST also weights the batch moments by background exposure. We test both on four held-out datasets, two CLIP backbones, and five stream regimes. Across four ViT-B/16 benchmarks, PI-LAST improves accuracy over LAST by 7.79 percentage points under class bursts (alpha=0.05) and 16.14 points on long-tail streams. RA-LAST nearly matches the best i.i.d. accuracy. Both beat cumulative centering (NEO) after a mid-stream domain switch. Inside three gradient-based TTA methods, RA-LAST averages 51.40% and PI-LAST 50.74%, against 43.30% for LAST, 48.73% for a scale-matched LAST, and 47.20% for NEO. Both lead on 100-class CIFAR-100, while simple mean centering leads on 10-class EuroSAT.

---


### 205. [MemDelta: Learning Long-Term Parametric Memory for LLM Agents through Selective Delta-Rule Updates](https://arxiv.org/abs/2612.32931)

**<font color=#1a73e8>作者：</font>** Chenxu Zhang, Weihan Peng, Pingwei Sun 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Long-running LLM agents require memory that evolves across sessions without eroding earlier knowledge. Parametric memory compresses interactions into a fixed-size state decoded into a reusable low-rank adapter, avoiding growing prompts and per-query retrieval. Yet coordinate-wise recurrent updates couple retention with overwriting, so new or noisy sessions interfere with competing preferences. We introduce MemDelta, a recurrent parametric memory framework built on selective delta-rule consolidation that decouples what to revise from how strongly to write. At each session, MemDelta first applies non-expansive projection subtraction along learned directions while leaving orthogonal memory intact. It then merges refined session content into a candidate state and scales each slot update through a decoupled selective write gate. Evaluations across four long-term memory benchmarks and three backbones confirm consistent gains in a fixed 352 KiB state: with Qwen3-8B on PERMA, PersonaMem-v2, and PrefEval, MemDelta reaches 70.63% macro accuracy, exceeding the strongest parametric and textual baselines by 6.24 and 18.34 pp. Equal-parameter ablations and interference analyses confirm directional subtraction as the primary driver while gating boosts shift robustness, writing 4.5 times faster than text summaries while reusing a fixed 36 MiB adapter across queries.

---


### 206. [TARGET-VLA: Mask-Guided Visual Retrieval for Robotic Manipulation](https://arxiv.org/abs/2612.32937)

**<font color=#1a73e8>作者：</font>** Zhiying Du, Junke Wang, Yaobo Liang 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision--language--action (VLA) policies can benefit from the fine-grained object-level and geometric information encoded by pretrained vision models. A key challenge is to retrieve information relevant to the current task and interaction from their dense, scene-wide representations. To address this challenge, we introduce \textbf{TARGET-VLA}, a vision--language--action (VLA) framework that integrates dense visual features into action prediction through task-guided retrieval. It adopts SAM3 to generate object and end-effector masks from text prompts. A mask-guided query transformer (MGQT) uses the masks to guide aggregation of SAM3 segmentation and DA3 depth features. Finally, an action expert combines the retrieved visual tokens with vision--language model (VLM) outputs to predict actions. Without robot-action pretraining, TARGET-VLA achieves an average task-chain length of 4.68 on CALVIN ABC$\rightarrow$D and 88.8\% success in zero-shot transfer from LIBERO to LIBERO-Plus. On three real-world manipulation tasks, it reaches 83.3\% task-averaged success, compared with 70.6\% for $\pi_{0.5}$. Ablation studies further show that the complete MGQT interface outperforms unguided query retrieval and the evaluated pooling and query interfaces with mask inputs.

---


### 207. [A Shared Causal Interface for Variable Binding Across Language Model Architectures](https://arxiv.org/abs/2612.32943)

**<font color=#1a73e8>作者：</font>** Xinlong Xu, Yoshua Y. Li  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Independently trained language models share compatible geometry for static factual knowledge, yet dynamic working memory (binding entities to mutable contextual roles) relies on low-rank representations whose underlying circuits vary across architectures. We ask whether independent models still converge on a shared causal interface for updating contextual state. Using role-contrast Procrustes alignment ($\Phi_{\mathrm{bind}}$), a closed-form scaled-orthogonal map fitted to residual differences for the same entity across roles, we test whether a mapped donor edit substitutes for a recipient's native counterfactual intervention. Across five 7B-12B families and 1.7B-30.5B scales spanning 2.5x residual width, $\Phi_{\mathrm{bind}}$ matches recipient-native edits across four core binding tasks (53-77% flip rates), tracks logical roles over surface order, and generalizes zero-shot to updating a seen role with an unseen fourth role. This binding subspace saturates by rank 32, survives erasing the top-128 semantic directions, and exhibits a functional double dissociation from entity-key alignment on factual versus contextual two-hop tasks. Transfer holds without self-attention (Mamba, RWKV-7), across sparse MoE (Qwen3-30B-A3B), across weight-tied looped depth (Ouro-2.6B) and their combination (Inkling-2-Mini), and without rotation across autoregressive post-training lineages. Finally, comparing from-scratch (LLaDA-1.5) and autoregressive-initialized (Dream-7B) masked-diffusion models shows that iterative denoising retains a compatible interface once edits persist across steps instead of being overwritten after a single pass. Representational convergence extends from static knowledge to a shared causal interface for dynamic working memory across modern sequence-modeling paradigms.

---


### 208. [PORT: Plug-In Capability Transfer Across Model Families](https://arxiv.org/abs/2612.32946)

**<font color=#1a73e8>作者：</font>** Wei Zhai, Xiang Liu, Ziwei Li 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Can a capability learned by one language model be transferred to a different model family and used there without retraining? Cross-family transfer typically requires retraining the target model, constructing a separate converter for each pair of models, or relying on a shared output space. We present PORT, which packages a capability as a self-contained, plug-in module rather than as behavior fused into a host model. Built once, the module produces predictions directly in a frozen target model's own output space through a parameter-free procedure called predictive-space realization; with no target-side training and no per-pair connector, the same module plugs unchanged into models of different sizes, architectures, and families. Across twelve frozen targets from four model families, two fixed biomedical modules reduce perplexity on all 24 module--target pairs. On the 18 pairs with different vocabularies, perplexity falls by 56.65% on average, and PORT outperforms both target-specific LoRA and DAPT on 14 of the 18 pairs. Across two target families outside its own, a single safety module reduces the mean attack success rate on harmful WildJailbreak prompts from 15.20% to 2.83%. These results demonstrate that a model capability can be packaged as a portable module -- learned once and reused across otherwise unrelated models.

---


### 209. [Blame Laundering: Log Deletion Attacks on Multi-Agent Failure Attribution](https://arxiv.org/abs/2612.32947)

**<font color=#1a73e8>作者：</font>** Jiajun Jiao  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> When a multi-agent collaboration fails, LLM judges audit its execution logs to identify the culprit. The agents provide these logs themselves, so an attacker agent may manipulate the audit. We introduce blame laundering: an attacker agent withholds the log of its fault and transfers the blame to an innocent agent. We test nine judges on 339 injected-fault traces from Who&When Pro and repeat the attack on 117 natural failures from Who&When: (a) On injected faults, withholding only the fault log transfers 54%-62% of correct audits, against 1%-9% for random deletion. On natural failures, it transfers 24%-62%, against 6%-19%. (b) The attacker does not even need to know where its fault is. It can simulate the audit on a local 30B model and choose the best deletion, which transfers 48%-58% for the eight API judges. (c) The judges can abstain but do so only 2%-21% of the time. Instead, they accuse the innocent agent with unchanged confidence. (d) Even when we state whose log is missing and let the judge accuse that agent, the attack transfers 29%-61%. Judges therefore need evidence outside the attacker's control. In a GSM8K application, a gateway logging every model call lets them identify the culprit again.

---


### 210. [EvoPart: An Open, Lightweight, and Strong Hypergraph Partitioner Evolved with LLM Coder](https://arxiv.org/abs/2612.32951)

**<font color=#1a73e8>作者：</font>** Yugao Zhu, Zhicheng Guo, Shaobo Wang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Hypergraph partitioning is a fundamental NP-hard problem in VLSI physical design, scientific computing and, increasingly, LLM infrastructure. Yet the field lacks an open partitioner that is at once lightweight, strong and fast: the most influential tool, hMETIS, is closed-source, and the leading open framework, KaHyPar, spans some 27,000 lines of C++, so recent work typically wraps hMETIS as a black box or replaces a single sub-step of KaHyPar. Coding agents such as AlphaEvolve and its open-source counterpart OpenEvolve offer a way forward, having already found better programs for problems including matrix multiplication. Building on OpenEvolve, we design a harness for evolving a whole solver rather than a single heuristic: it places programs in the MAP-Elites grid by behavior (running time and relative strength across k) rather than text, deduplicates programs by partition fingerprinting, and feeds the measured per-instance cut and wall time back into the prompt. Starting from a round-robin initial program whose cut is 97x KaHyPar's, a single 200-iteration run yields EvoPart: a lightweight and strong partitioner of 1,186 lines of single-threaded C++ in one file, 22.5x less code than KaHyPar. On the full ISPD98 and Titan23 benchmarks, its cut is 5.5% lower than KaHyPar's in 70% of KaHyPar's wall time and 5.1% lower than hMETIS's at about the same wall time, with 30 of the 40 instances unseen during evolution. It contains a new coarsening technique: racing two coarsenings with opposite net-size priorities inside the restarts. It also re-partitions each pair of final blocks differently from existing partitioners, by combining a V-cycle, flow refinement and a multilevel bisection from scratch. We release the partitioner and the harness at this https URL

---


### 211. [Ask the LLM Again or Ask Someone Else? How Repeated Failures of Large Language Models Change the Value of Human Review](https://arxiv.org/abs/2612.32959)

**<font color=#1a73e8>作者：</font>** Zihan Chen, Di Mu  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> When a large language model (LLM) gives a wrong answer, the usual fix is to ask it again. Self-consistency, voting and retries rest on repeated calls to one model, often in place of human review. Research on human-AI complementarity shows that a person who is less accurate than an AI can still add value. We ask how much a person adds once the AI has failed. Repeated calls to one model make correlated errors, so a question the model got wrong once is likely to defeat it again. Whether a human in the loop does better depends on why the question is hard: hard for everyone, or hard for this model as it was prompted. We study ChatBench (396 questions answered by 643 people, GPT-4o and Llama-3.1-8B), a wisdom-of-crowds game, and six open models. On a fresh question GPT-4o is right 87.0% of the time and a random person 58.7%. After one wrong GPT-4o answer, another call is right 20.8% of the time and a person 51.1%. After three, the figures are 7.4% and 55.9%. In mathematics another call and a person are tied after one wrong answer (32.7% and 32.4%), and the person leads after three (14.2% and 31.2%). GPT-4o's first failure marks a harder question, but its further failures mark the model. The questions it fails most persistently are easier for people, which no common difficulty scale can produce. After a failure, a second source is worth its accuracy minus its overlap with the failed answer. GPT-4o asked in a different way, with solved examples, checks its own failures about as well as a person; the open models' personas and higher-temperature retries do not. In the game, players shown the same earlier answers as a failed player were worse checks. When a test confirms a failure, changing the second attempt beats repeating it. Without such a test, a retry disagrees with 27.0% of an open model's wrong answers and a person with 82.8%. Average accuracy is a poor guide to the value of human review.

---


### 212. [Revisiting Project Experience for Organizational Learning: A Temporally Constrained Multimodal Retrieval Framework](https://arxiv.org/abs/2612.32962)

**<font color=#1a73e8>作者：</font>** Takato Yasuno  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Recorded technical meetings contain spoken accounts of practical experience alongside diagrams, photographs, and shared design documents. Making such material searchable requires more than producing plausible answers: a prototype must preserve source identity, respect the time at which evidence becomes available, and distinguish retrieved identifiers from semantically valid support. This paper specifies a prototyping methodology for locally executed, incremental multimodal meeting retrieval-augmented generation (RAG). Its contributions are a provenance-preserving conversion of utterances and representative screen frames; a checkpointed comparison between a transcript-only LightRAG condition and a direct-image RAG-Anything condition; and a reference-freeze and bounded-evidence review protocol that separates provisional AI-only assessment from human confirmation. The case study covers two chronological meeting snapshots of one repair-design project and five fixed organizational-experience questions. Graph growth, identifier-based retrieval coverage, citation existence, source support, perspective fit, and abstention appropriateness are treated as distinct observations. The pilot uses AI references and AI ratings only; expert-reviewed gold sets are future work. The completed prototype exposed low identifier coverage, unresolved factual support, and context truncation despite successful execution. A separately validated experience synthesis over the five questions produced one evidence-linked candidate and four unknown outputs; these are feasibility observations, not evidence of improved retrieval or organizational learning. Local model execution, bounded context use, validated candidate extraction, and explicit failure recovery support reproducibility without exporting meeting material. No retrieval-quality improvement or practical benefit is claimed.

---


### 213. [From Substitution to Augmentation: How Generative AI Changes Temporal Coordination in Distributed Teams](https://arxiv.org/abs/2612.32963)

**<font color=#1a73e8>作者：</font>** Bruce, Lynn Wu, Wei Thoo Yue 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Generative AI can answer developers questions while senior colleagues are offline, potentially improving productivity for both teams and individuals. Using company records covering 7,074 teams at a global technology firm from January 2024 through May 2025, we study whether an AI coding assistant is especially valuable to teams whose members work across time zones. In such teams, junior developers may otherwise wait for senior expertise. At the team level, adoption increases software releases by 7% and code submissions and review requests by 92%. These gains grow with the time-zone gap among team members, particularly between junior and senior members, but are unrelated to physical distance or gaps among junior members. At the individual level, in months when junior developers use AI, those with wider time-zone gaps to senior colleagues shift from review requests toward code submissions. Senior developers also make more submissions, including those who never use the assistant. Together, these findings suggest that AI improves team productivity by reducing delays in junior developers access to expertise while also improving individual productivity by enabling juniors to work more independently and allowing seniors to focus on their own work. More broadly, when organizational expertise is documented and accessible to AI, firms may coordinate more effectively across wider time-zone gaps and gain greater flexibility in where they locate junior talent relative to senior colleagues. The larger gains in teams with wider time-zone gaps suggest that AI and distributed staffing may complement each other.

---


### 214. [RadarAgent: Agentic Tool Utilization for Radar-to-Language Understanding](https://arxiv.org/abs/2612.32980)

**<font color=#1a73e8>作者：</font>** Shuang He, Yixuan Gao, Rajalakshmi Nandakumar  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> MmWave radar senses human motion without recording appearance or identity, which makes it attractive for privacy-aware applications. However, its raw point clouds and signal-level features are hard for people to read. Existing radar-language models make such data queryable by training a radar tokenizer aligned to a language model, at the cost of specialized pipelines, paired data, and architecture-specific engineering. We present RadarAgent, an agentic framework that exposes radar processing as callable tools and lets a foundation model reason over them to describe motion in natural language, with no radar-token pretraining. In HumanML3D-style motion captioning, it exceeds the RadarLLM baseline on key semantic metrics across several backbones, improving ROUGE-L from 36.0 to 39.6 and BERTScore from 83.3 to 90.7, and tool calling clearly outperforms flat feature prompting.

---


### 215. [Towards Safer Large Vision Language Models via Agentic Unsafe Intent Clarification](https://arxiv.org/abs/2612.33002)

**<font color=#1a73e8>作者：</font>** Xinyue Lou, Jinan Xu, Xiangyu Shi 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> The introduction of multimodal information expands the safety risk of Large Vision Language Models (LVLMs). In particular, malicious intent may be implicitly revealed through cross-modal interactions, where the safe content in one modality may become unsafe when combined with other modalities. Existing inference-time defense methods typically rely on safety detection at surface-level, failing to discover the implicit risks. To address these challenges, we propose AUIC, an agentic unsafe intent clarification framework based on safety-aware multimodal query rewriting and a proactive retrieval-augmented defense mechanism. We first leverage the reinforcement learning to post-train a Query Rewriting model. The model is integrated into the inference process and analyzes image and text information in a step-guided manner to clarify the user's original intent, generating refined queries. AUIC then adopts a proactive inquiry mechanism that clarifies the safety knowledge required based on the refined query. When the LVLM lacks the safety knowledge, the framework employs a retrieval-augmented mechanism to introduce relevant safety regulations toward generating responses that are both safe and helpful. The two-stage clarification process enables the inferred unsafe intent to interact with the model's intrinsic reasoning capability. Extensive experiments show that AUIC improves the safety of LVLMs while maintaining general performance. In particular, Qwen3-VL-8B-Thinking achieves a safe response rate of 92.22% on the SIUO benchmark, which focuses on cross-modal implicit safety risks.

---


### 216. [Expanding Language Models: An Alternative Path for Test-Time Scaling](https://arxiv.org/abs/2612.33003)

**<font color=#1a73e8>作者：</font>** Siddhartha Datta, Ashton Anderson, Richard Zemel  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> While test-time scaling (TTS) has proven itself to be a scalable paradigm to solve tasks of increasing complexity, current TTS architectures are over-reliant on looping through model layers in an unstructured and uncontrolled manner. We repurpose recurrence for looping through a self-expansion layer that generates layers per token, such that the model adaptively increases depth with respect to its input. This Expanding Language Model (ELM) architecture is the first TTS architecture that introduces intermediate (latent) computation between layers in a model, and yields strong TTS performance on mathematical reasoning tasks. With a Router ELM, we further demonstrate compute optimality, where the correct amount of compute is allocated per token to achieve better gains from TTS. This alternative paradigm unlocks different possibilities for efficient and reliable TTS.

---


### 217. [BenchPress: Evaluation Planning with Cognitive-Ability Tags Aligned to LLM Benchmark Score Patterns](https://arxiv.org/abs/2612.33010)

**<font color=#1a73e8>作者：</font>** Giyoon Jang, Seonghyeon Cho, Doyun Kim 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> As the ecosystem for evaluating Large Language Models (LLMs) expands, selecting the right benchmarks has become a decision-making bottleneck. While existing leaderboards and frameworks partially alleviate this, they do not directly support constructing evaluation sets tailored to specific user objectives or interpreting the subsequent results. This leaves model evaluation reliant on post-hoc, benchmark-centric choices, significantly increasing the burden of evaluation design. In this paper, we propose BenchPress, a system that generates and refines benchmark classification criteria through an LLM-driven, closed-loop cognitive-ability tagging pipeline. BenchPress structures diverse benchmarks into a cognitive-ability-centric taxonomy. When a user selects a target ability, the system automatically constructs a customized evaluation dataset. By providing associated model references and quantitative scoring criteria, BenchPress enables a seamless workflow from dataset construction to result interpretation. Our ability-based tags effectively classify existing benchmarks, and the accompanying web interface allows users to efficiently explore customized benchmark sets and reference scores matching their specific evaluation goals. A demo video is available at this https URL.

---


### 218. [PRICE: Propagation-Risk-Informed Dynamic Diffusion Caching under Exact Compute Budgets](https://arxiv.org/abs/2612.33015)

**<font color=#1a73e8>作者：</font>** Zekai Yu, Tong Zhao, Chi Zhang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Diffusion caching accelerates sampling by reusing features across denoising steps. Given a target compute budget, a caching policy must decide which steps should use full computation and which can reuse the cache. Existing adaptive caching methods often make this decision based on local signals, such as the difference between adjacent steps. However, the goal of caching is to preserve the final output of full computation, and a small local error does not always lead to a small final error. Our single-step caching experiments show that similar local errors can have very different final effects depending on where they occur in the denoising process. Motivated by this observation, we propose PRICE (Propagation-Risk-Informed Caching under Exact Budgets), a training-free method that estimates this final effect from the local discrepancy, solver step size, and downstream propagation. At each step, it compares the estimated risk with offline reference risks for the remaining steps and adjusts the threshold to the remaining reuse quota. On FLUX.1-dev, Qwen-Image, and Wan2.1, PRICE achieves 5.24x, 6.87x, and 3.49x acceleration, respectively, while better preserving full computation outputs than representative caching baselines and maintaining competitive perceptual quality.

---


### 219. [Generalization Beyond Coding: An Empirical Comparison of Coding Agents and Purpose-Built Agents](https://arxiv.org/abs/2612.33016)

**<font color=#1a73e8>作者：</font>** Jiacheng Sang, Shicheng Liu, Marquita Ellis 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Recent advances in large language models (LLMs) have enabled both general-purpose coding agents and highly specialized, purpose-built agents to tackle complex real-world tasks. This raises a key question: Are coding agents now advanced enough to render bespoke engineering obsolete, or do specialized agents still offer essential advantages? To address this, we introduce an AI-assisted procedure that systematically identifies, verifies, and standardizes state-of-the-art purpose-built agents, enabling rigorous, apples-to-apples comparison. Using this methodology, we present the first controlled evaluation of Codex -- a frontier general-purpose coding agent -- against specialized agents across 20 non-coding benchmarks in areas such as finance, clinical reasoning, data analysis, information retrieval, and scientific research. By holding the underlying language model and evaluation protocols constant, we find that Codex significantly outperforms purpose-built agents on 5 benchmarks, shows no statistically significant difference on 12, and significantly underperforms on only 3. To assess whether these findings generalize beyond Codex, we repeat the comparison with Claude Code on 9 benchmarks and observe a similar overall pattern. These findings reveal that many previously assumed benefits of bespoke engineering diminish under controlled conditions, and that in some cases, added system complexity can hinder performance compared to the end-to-end approach of general-purpose coding agents. However, specialized agents remain valuable for tasks requiring tailored tools or highly precise, verifiable procedures. Our work provides new empirical insights and an AI-assisted, reproducible framework for benchmarking and comparing AI agents across diverse domains.

---


### 220. [AgentForgetBench: A Benchmark for Deletion Granularity in Agent Memory](https://arxiv.org/abs/2612.33038)

**<font color=#1a73e8>作者：</font>** Qingchuan Lyu, Qinyong Wang  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Agent memories go stale as the world changes, and every deletion in a harness acts at an object (one fact), event (one message), or association (file or group) granularity. When a granularity bundles outdated and valid facts, deleting it erases valid memory too, yet existing benchmarks rarely isolate granularity from policy. We introduce AgentForgetBench, spanning three natural streams (Lichess, Open Food Facts with simulated compaction, Pokemon Showdown), synthetic worlds, and three deployed-store audits (Graphiti mixing, MemMachine derived deletion, Mem0 editing). It holds policy proposals fixed across granularities and separates target removal from collateral loss on GLM-5.3 Flash, Muse Spark 1.3, and Qwen 3.5 9B. We find: (1) summary compaction causes retrieval loss even lossless rewriting cannot fix; (2) when an LLM edits multi-fact Mem0 entries, default prompts break down after three updates, whereas appending an explicit rule to update only changed facts lifts clean updates while keeping untouched facts; and (3) across four policies in synthetic worlds, granularity shifts outcomes more than policy choice, flips top rankings, and has no universal winner. Agent memory systems need traceable summaries and adaptive deletion scope, while forgetting benchmarks should declare deletion granularity and report targets, valid siblings, and collateral together. GitHub Repo: this https URL.

---


### 221. [SpecuSpace: A Controlled Benchmark for Spatial Reasoning with Mirror Reflections](https://arxiv.org/abs/2612.33040)

**<font color=#1a73e8>作者：</font>** Qingzheng Xu, Chen Liu, Ru Cao 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Spatial reasoning in vision-language models (VLMs) assumes that every object instance in an image is a physical object. A mirror breaks this assumption, and two mirrors break it many times over. We introduce SpecuSpace, a benchmark for spatial reasoning with reflections, with 14.3K questions over 20 subtasks in five dimensions on lab RGB-D recordings and in-the-wild photos. Its core is a controlled testbed in which mirror angle, object density and viewpoint change one at a time while each object arrangement stays in place, so that the effect of the reflections can be isolated. Between two mirrors, open-weight VLMs often report twice the objects that are there. They almost always register that some objects are reflections, yet count reflections as objects, even on frames where they label each marked reflection correctly, and the over-count grows with the reflected copies regardless of model scale or reasoning. The newest proprietary models are far more accurate but still over-count as the copies multiply. Graying out both mirrors almost removes the over-count, which locates its cause in the reflected instances. GeoProbe, a suite of training-free probes that give frozen VLMs increasingly explicit geometry, tests this diagnosis beyond the controlled frames. A hint, a depth map or the reflector outline leaves the over-count in place, and only the probe that marks which instances are virtual removes it, cutting the share of answers that double the count from 62% to 4%.

---


### 222. [CryptoCTBench: Can LLMs Write Correct, Constant-Time Cryptography? Evidence from ML-KEM and Ascon](https://arxiv.org/abs/2612.33042)

**<font color=#1a73e8>作者：</font>** Vijay Dahiphale  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Large language models now generate cryptographic code, and NIST has standardized the post-quantum ML-KEM as FIPS 203 and the lightweight Ascon as SP 800-232, replacing the round-three Kyber and Ascon v1.2 submissions. With CryptoCTBench, a benchmark for LLM-generated implementations of both standards, we ask whether models implement the superseded versions, whether their correct code is constant-time on the processors it targets, whether prompting helps, and whether a passing self-test can hide a broken cipher. In short, the flagship models mostly write correct code, but correct is not the same as constant-time. We collected 780 generations of C code for Ascon-AEAD128 and ML-KEM-768 from 13 model entries under 3 prompt conditions, tested them against pinned vectors of both versions and for silent breakage, and checked the correct ones for divides on secret data per target, Valgrind taint and emulated Cortex-M0 cycle counts. The flagship models, chosen before the run, passed every official vector in 17 to 20 of 20 zero-shot samples, and none of the 556 samples that built and ran consistently implemented a superseded version. On an emulated Cortex-M0, 48.8% of the correct ML-KEM samples (-Os builds) had an input-dependent cycle count, and a rule for division on secret data found a divide that the Cortex-M0 keeps even at -O2 in 46.3% of them, where gcc on x86-64 keeps 1.7%; at -Os x86-64 keeps one in 52.9%. In the models that rarely wrote correct code, a passing self-test meant little: every sample of gpt-oss-120b and GPT-4o that passed its own test fails the official vectors, and 14 of gpt-oss-120b's 18 and 13 of GPT-4o's 13 such samples carry a breakage flag. We release the harness, prompts and data as CryptoCTBench, with the generated code marked as insecure.

---


### 223. [Efficient Calibration via Rejection Sampling](https://arxiv.org/abs/2612.33043)

**<font color=#1a73e8>作者：</font>** Yahel Uffenheimer, Omri Weinstein  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> *Exponential Tilting* (ET) is a classical technique for model calibration, alignment and reward maximization. For a given statistic (reward) function $f$, ET transforms a base model distribution $Q$ via the multiplicative update rule $Q^\alpha \propto Q\cdot \exp(\alpha \cdot f)$. Braverman et al. (ICML 2020) showed that fitting $\alpha$ to minimize cross-entropy loss against some reference distribution, ensures the tilted model does not lose quality, while maximizing the *average* value of $f$. Unfortunately, ET has a prohibitive computational cost of computing the normalizing partition function, requiring multiple forward passes to evaluate $f$ on the full support of tokens, which renders this technique impractical in the auto-regressive LLM setup.
We propose a natural, highly efficient algorithm for implicitly sampling from the tilted distribution via rejection-sampling, which dramatically reduces the query access to the tilted model and avoids computing the normalizing partition function altogether. We demonstrate the efficiency of our technique in theory and practice, by analyzing the expected query count and upper bounding it in terms of the cross-entropy distance to the base model and the ``variance" of $f$. We then corroborate our bounds on small-size LLMs (Qwen2.5, Qwen3 and SmolLM3), applying our approach to the substantive case study of *entropy calibration* of LLMs (Cao et al., NeurIPS 2025). Our experiments show improvement in entropy miscalibration in base models, while incurring 10--30\% additional sampling attempts due to rejections. Our bounds predict that this overhead decreases as models become more capable.

---


### 224. [FisherAcc: Minute-Scale Full-Parameter Empirical Fisher Eigenspaces for 550B LLMs](https://arxiv.org/abs/2612.33050)

**<font color=#1a73e8>作者：</font>** Qihong Lin, Jiang Liu, Zhi Zhou 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Recent work shows that the leading eigenspace of the full-parameter empirical Fisher matrix captures the steepest cross-layer update directions in large language models, enabling mechanistic curvature diagnosis and reinforcement-learning-free (RL-free) static weight editing. On half-trillion-parameter (550B) sparse Mixture-of-Experts (MoE) models, however, conventional iterative eigensolvers that preserve cross-layer coupling must repeatedly sweep all parameters and maintain tens of terabytes of Krylov basis vectors, resulting in out-of-memory (OOM) failures or multi-day runtimes. Because the empirical Fisher matrix exhibits an extremely tall-and-thin low-rank dual structure and concentrates its dominant spectral energy in a small subset of shared parameters, we propose FisherAcc, an algorithm--system co-design framework. Algorithmically, FisherAcc uses single-pass dual lifting to compress repeated full-parameter weight-gradient backpropagation down to a single pass, and introduces MoE split-rank lifting to cut routed-expert outer-product compute and temporary shard volume by 40%. At the system level, built around this sole multi-direction streaming backward pass, FisherAcc coordinates static reuse with four-tier storage, on-chip fused kernels, a five-track asynchronous pipeline with on-demand persistence, and swapless multi-NUMA host page-table governance. On Ascend 910B clusters, FisherAcc completes full-parameter decomposition across five architectures from 0.6B to 550B in 1.48--18.1 minutes. On 0.6B--35B models it delivers 36.6x--145x speedups over naive exact baselines; previously OOM 284B and 550B models finish in 7.85 and 18.1 minutes on 32 NPUs (full-parameter FP64 minimum principal-angle cosine 0.9994 against the synchronous reference), bringing half-trillion-scale second-order geometry into same-day multi-round iteration.

---


### 225. [Choose Your Moment: Selective Evolution of LLM Agents via Latent Reasoning Dynamics](https://arxiv.org/abs/2612.33056)

**<font color=#1a73e8>作者：</font>** Wenhao Yuan, Chenchen Lin, Jian Chen 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Long-horizon LLM agents can continually improve by consolidating accumulated experience into their model parameters, yet indiscriminate updating is neither necessary nor always beneficial. Frequent updates incur substantial training costs and may overfit transient experience or interfere with previously acquired capabilities, whereas delayed updates can force agents to repeatedly reconstruct reasoning patterns that could have been internalized. This raises a key question for self-evolving agents: \textit{when is model evolution actually worthwhile?} In this paper, we study this problem through the lens of latent reasoning dynamics and introduce \textsc{Latch}, a selective evolution framework that encodes \underline{lat}ent reasoning traje\underline{c}tories and extracts deep-to-s\underline{h}allow reasoning corrections. We further characterize whether these corrections are locally realizable by a shared parameter change and remain consistent across past queries, providing evidence of whether the accumulated reasoning patterns can be jointly internalized. These signals are then used to predict the finite-horizon advantage of updating immediately over waiting, supervised by paired update--wait rollouts that measure downstream task performance and capability retention. For evolution steps predicted to be worthwhile, we perform on-policy self-distillation, using a frozen deeper reasoning path to supervise the current shallow model on student-generated prefixes while using experience replay to mitigate degradation of prior capabilities. Experiments across long-horizon benchmarks demonstrate consistent improvements in cumulative task utility and capability retention with reduced update overhead.

---


### 226. [Co-Founding with AI: A Longitudinal Study of LLM-Supported Entrepreneurial Decision Making During E-Commerce Launch](https://arxiv.org/abs/2612.33059)

**<font color=#1a73e8>作者：</font>** Po-Ming Law, Junze Li, Weizhi Li 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Large language models are becoming ongoing partners in entrepreneurial work, yet little is known about how entrepreneurs make decisions with them over time. We conducted a 90-day diary study with 15 experienced e-commerce entrepreneurs who launched new e-commerce ventures with an AI co-founder. Our findings characterize the decisions entrepreneurs made, the resources that informed those decisions, when they retained or delegated decision authority, and how decision-making work was divided between entrepreneur and AI. Building on these findings, we identify challenges in automating entrepreneurial decision making, including physical understanding, social capital and participation, missing context, and risks involving reputation, money, and personal values. We propose a design space of agentic e-commerce systems along two dimensions: degree of automation and business focus. The design space highlights challenges and research opportunities across founder-focused vs product-focused ventures, and across autonomous vs assisted systems.

---


### 227. [GenEAES: A Framework for Generative Explainable Essay Scoring using Reinforcement Learning](https://arxiv.org/abs/2612.33064)

**<font color=#1a73e8>作者：</font>** Marwan Sayed, Sohaila Eltanbouly, Tamer Elsayed  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Automated Essay Scoring (AES) systems typically provide numerical scores without explaining the score or how a student can improve. Although LLMs can generate feedback, prompting large models is costly, while supervised distillation mainly teaches smaller models to imitate fixed demonstrations. We propose GenEAES, a reinforcement learning framework for cross-prompt trait scoring that trains a small LLM to jointly generate feedback and predict a trait score. The model is warm-started through supervised fine-tuning on teacher-generated demonstrations and then optimized with DAPO using rewards for exact and graded scoring accuracy, and feedback quality assessed through rubric-specific and trait-generic checklists. We evaluate the framework on Arabic AES for the development and mechanics traits, achieving state-of-the-art performance on development and competitive performance on mechanics, while generating rubric-grounded feedback.

---


### 228. [Understanding the "Recursive" in Recursive Self-Improvement: Lessons from Automated Kernel Optimization](https://arxiv.org/abs/2612.33075)

**<font color=#1a73e8>作者：</font>** Chenxu Zhang, Jianchao Tan, Jiayu Qin 等 15 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Coding agents plateau in local optima during kernel optimization because successive edits tune around an unchanged hardware bottleneck. Recursive self-improvement asks whether execution experience can improve not only the target kernel, but also the optimizer guiding future searches -- and help construct stronger successor optimizers. We introduce RSI-Kernel, a two-loop AI accelerator kernel optimization framework decoupling the accepted kernel, structured mechanism evidence, and conditional search policy: its inner loop runs evidence-guided refinement, while its outer loop distills reusable rules and initializes successor updates from learned parent policies. Charging policy learning upfront ($\approx 16$M tokens), RSI-Kernel beats strong coding agents on QuantMatmul (+3.01 benchmark points over persistent Codex CLI, +4.07 over native /goal) and lifts a held-out fused add-norm-quant operator by +4.27 points over an unlearned policy. Scaling search to 500 versions on blockwise 4-bit weight matmul uncovers 15 late promotions beyond v64 (+10.19 points; $2.42$-$2.60\times$ geometric-mean speedup), while explicit rules cut plateau-escape cost by $6\times$. In a fully measured DepthwiseConv2D run, inheriting a learned parent beats rewriting from scratch under identical feedback (+0.60 pts, 10% fewer tokens); on Kimi Delta Attention (KDA) kernels under real serving workloads, segment-parallel recurrence, block-solve decomposition, and on-chip reuse accelerate the standalone operator by $1.53\times$ and full-model KDA core by $1.41$-$1.51\times$.

---


### 229. [How Much Is Inferred? Measuring Lexically-Grounded Inferential Distance in Datasets and Models](https://arxiv.org/abs/2612.33079)

**<font color=#1a73e8>作者：</font>** Ohad Rozen, Arie Cattan, Ido Dagan  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> While much prior work involving the textual entailment relation between pairs of texts focuses on recognizing its existence, or generating texts that satisfy it, little attention has been given to measuring the semantic gap between the entailing and entailed texts. In this work, we introduce inferential distance, a discrete, lexically grounded metric that quantifies the amount of newly inferred content introduced in a hypothesis relative to its premise. Based on quantifying lexically-novel "atomic" information units, our framework also includes an informative typology that classifies inferences into paraphrase, common-sense reasoning, and specialized knowledge. We further propose an LLM-based pipeline for automatically computing inferential distance and classifying inference types, and validate its reliability against human judgments. Through evaluation across Natural Language Inference and abstractive summarization benchmarks, we show that inferential distance serves as a powerful diagnostic tool that captures intrinsic dataset difficulty. Furthermore, in entailment tasks models miss more valid entailments as inferential distance grows. In text generation settings models exhibit lower levels of abstraction than gold references.

---


### 230. [Before, After, and Four Years On: How ChatGPT Changed Global and Sri Lankan IT Careers (2022-2026)](https://arxiv.org/abs/2612.33093)

**<font color=#1a73e8>作者：</font>** Saadh Jawwadh  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Four years after ChatGPT launched in November 2022, debate over IT careers still swings between mass job-loss warnings and claims of effortless speedups. This review synthesizes 51 academic, administrative, repository, macro-layoff, and frontier-lab sources (2022-2026), anchored by 77 quote-verified records from 10 open-access papers. Controlled trials report 21%-55.8% faster coding (+26.08% corporate tasks), yet gains fade in mature settings: meta-analytic estimates fall from g=0.73 in labs to g=0.19 in enterprise and g=0.01 in open-source code, experienced maintainers ran 19% slower, Cursor raised composite static-analysis warnings by 30.26% and cognitive complexity by 41.64%, and DORA 2025 links 90% daily AI use to lower delivery stability. On layoffs, the 2022-2023 peak (265,660 cuts) began before ChatGPT from pandemic overhiring and rate hikes, before shifting to "AI-washing" and 14%-20% U.S. entry-level contraction. Sri Lanka combines South Asia's highest AI posting share (7.3%) with its lowest complementarity and 2022 migration losses, despite $1.5B-$1.64B IT/ITES exports. We close with Forward Deployed Engineering, an AI-off undergraduate roadmap, and five engineer pivot tracks.

---


### 231. [Frontier vision-language models match specialised models on chest X-rays and locate findings better](https://arxiv.org/abs/2612.33094)

**<font color=#1a73e8>作者：</font>** Yijun Zhou, Torsten Hoefler, Benedikt Helgason  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Frontier vision-language models (VLMs), such as GPT, Claude, and Gemini, now succeed in many fields, from mathematics and coding to science. They also process photographs, documents, and charts, reason about them, and write detailed reports. In contrast, artificial intelligence for analysing chest radiographs usually relies on specialised models, namely medical VLMs trained specifically on medical data and classifiers trained on labelled radiographs. Yet the latest frontier VLMs have not been compared with these specialised models on the same images, for detecting a finding as well as locating it. We therefore compare Claude Fable 5.2, GPT-6.2 Astra, and Gemini 4 Neon with 15 open medical VLMs, 16 open general VLMs, and two classifiers on 1,000 public chest radiographs. A short prompt asks for two probabilities, one for lung opacity consistent with pneumonia and one for pneumothorax. A long prompt with boxes also asks the model to locate findings. We compare the predicted boxes with expert annotations. In accuracy, Astra ranks first on three of the four classification tasks, with an AUROC of 0.866 on lung opacity, against 0.857 for the best open medical VLM and at most 0.742 for the classifiers. In localisation, all three frontier VLMs place boxes with a higher mean overlap on lung opacity than every open VLM we could score. Furthermore, their AUROCs change by at most 0.024 under the long prompt, whereas those of the open medical VLMs fall by a median of 0.064. Taken together, these results show that frontier VLMs can match or beat models trained specifically for medicine, not only in accuracy, but also in localisation and in robustness to the prompt. However, the best open VLM on lung opacity has only 4.3 billion parameters, so a hospital can run it on its own graphics card and keep the images on site.

---


### 232. [ScenePress: Fast, Low-Cost, Simulation-Ready Indoor Worlds from Lightweight LLMs](https://arxiv.org/abs/2612.33100)

**<font color=#1a73e8>作者：</font>** Yi-Hua Huang, Yuting He, Ziyi Yang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Robot policies need varied indoor worlds for training and unfamiliar layouts for testing. For a kitchen retrieval task, each new layout must still have doors that open and shelves that hold graspable objects. The cost and time of building each world limit the range of settings a policy can encounter. To control scene-authoring costs, ScenePress supports lightweight language models through either low-cost APIs or self-hosted open-weight deployments. Both use the same harness to turn prompts into simulation-ready indoor scenes. The model chooses the furnishings and describes their appearance, supports and spatial relations in a high-level language. These relations narrow the search for poses so a CPU compiler can quickly lay out the room. When a placement fails a check, the compiler reports the violated rule and can return a tested edit at the responsible source line. In PartKit, a lightweight model turns an asset description into a retrieval query, selects a program and sets dimensions, style and part counts. The program builds the visible parts, joints and interior supports from these shared settings. We generate settings ranging from homes to pharmacies and robotics labs. On seven household prompts, median generation time was 7.5 minutes and mean online cost was $0.16 per scene. We further validate the generated scenes through robot task execution in simulation, demonstrating their utility as interactive environments for embodied agents. The source code is available at this https URL.

---


### 233. [Measuring and Explaining the Detection Boundary of Static Security Analysis for Model Context Protocol Servers: A Mutation-Based Study](https://arxiv.org/abs/2612.33110)

**<font color=#1a73e8>作者：</font>** Farid Feyzi, Elaheh Moharamkhani, Hirad Azarnoush  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Static security analyzers are the first automated line of defense for Model Context Protocol (MCP) servers, yet their value has not been measured against controlled ground truth. We present muMCP, a mutation-based framework in which a 30-operator catalog injects single-site security-property violations into MCP servers, a five-gate runtime Security Oracle proves each violation on an independent evidence channel, and a strict attribution protocol scores each analyzer on the same corpus. On a synthetic development corpus, a seven-analyzer battery detects 20.4% of 49 primary mutants; on a held-out corpus of 52 oracle-validated mutants on 11 real servers from 7 independent projects, the same battery detects none (exact CI [0.0, 6.8]), and the zero survives every attribution policy, rescan, and control. We then add the two missing capabilities: a 12-rule MCP-aware Semgrep pack and a 13-query CodeQL pack with interfile taint and dead-guard queries. On the same mutants the union detects 14 (26.9%, exact McNemar p=1.22e-4); the delta is carried by the syntactic arm alone and may be optimistic, since the instruments and the mutants share authors. Yet all 14 detections carry one syntactic residue, the capability-verified taint queries contribute zero strict detections, and residue-free violations cross every measured instrument; a controlled representation-change experiment reproduces the split causally. The boundary is representational, not merely evidential: on this corpus, the evaluated analyzers recognize code-level residues of broken controls rather than the violated security properties themselves. Complementary studies (LLM-based mutant generation, no novel weakness class; a schema-pinning defense on a 45-event drift corpus) and an OWASP MCP Top 10 mapping bound the framework's reach. All operators, mutants, oracle evidence, instruments, and raw outputs are publicly released.

---


### 234. [Socratic Elenchus-Inspired Multi-Agent Debate for Mitigating Hallucinations in Large Language Models](https://arxiv.org/abs/2612.33133)

**<font color=#1a73e8>作者：</font>** Jiacheng Huang, Tao Han, Ning Yu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Hallucination in large language models poses a substantial barrier to their reliable application in high-stakes engineering and decision-making domains. Existing post-hoc correction methods, such as self-reflection and agent-based debate, offer partial relief but often suffer from convergence to flawed consensus, or adversarial degeneration. In this study, we propose a novel debate framework inspired by the classical Socratic method, which emphasizes critical questioning and conceptual clarification as a means of improving reasoning accuracy. The proposed system organizes multiple language model agents into structured roles and orchestrates a three-phase interaction comprising initial answer generation, iterative Socratic questioning, and final judgment. Different from previous adversarial debates, our method encourages epistemic transparency by guiding agents to challenge assumptions, examine vague definitions, and resolve inconsistencies through structured dialogue. Experimental results on both open-source and commercial language models show consistent improvements in factual accuracy over strong baselines, including recent multi-agent debate methods. The proposed framework offers a lightweight, model-agnostic, and interpretable solution to hallucination mitigation, with potential applications in knowledge-intensive artificial intelligence systems where trust and reliability are paramount.

---


### 235. [Which Layer Said It? Text Attribution and Evidence Selection in Video Question Answering](https://arxiv.org/abs/2612.33140)

**<font color=#1a73e8>作者：</font>** Kairan Zhou, Lemin Fang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Does learning to identify added text help video models answer questions about the original footage? Across seven models on 1,114 MME-VideoOCR questions, displaying a wrong option reduces accuracy by 8.3 to 15.8 percentage points. On 906 matched questions, the mean loss is 11.9 points for a wrong option and 1.9 for a plausible answer outside the list. At a fixed budget of 26,000 examples, we allocate 6,000 to either attribution training or additional augmented scene questions. Attribution raises Qwen3-VL-4B's balanced source accuracy by 19.0 points, yet its accuracy under conflict averages 2.1 points lower across three seeds. These results support evaluating source judgments and answer choices separately.

---


### 236. [Recall Is Not Enough: Two Small-Scale Diagnostics of Unprompted Personal-Memory Use in LLMs](https://arxiv.org/abs/2612.33143)

**<font color=#1a73e8>作者：</font>** HuangSheng Gan  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Assistants with long-term memory keep facts about a user in the context window or in the weights. We ask whether a stored fact is used when a later request depends on it only through commonsense and the user does not mention it, such as a tree-nut allergy and a later request for a macaron recipe. Measuring this requires separating memory use from generic advice and from the mere effect of added context. We propose two inexpensive controls, a counterfactual non-owner condition and length-matched non-personal filler, and apply them in two small studies on InMind under pre-specified decision rules. In both memory forms we tested, the fact is recalled when asked directly, and the failures arise when it must be brought up and applied unprompted. Per-user LoRA adapters trained on direct questions about the fact recall it 94% of the time but apply it in a personalized way only 6% of the time, against 73% with the fact in context. Their training data never show the fact being applied, so part of this gap may come from how they were trained rather than from storing the fact in the weights. With memories in context, adding other users' facts lowers application, but on the primary model length-matched non-personal text lowers it at least as much, so the drop cannot be attributed to personal memories competing. Tagging the relevant memory does not restore reliable use, since most remaining failures mention the fact but miss its implication. Memories also surface in most answers to unrelated requests. Claims about memory use and memory interference should be checked against both controls.

---


### 237. [Logo Is All You Need? Shortcut Learning and Score Inflation in Preference-Tuned Video Evaluators](https://arxiv.org/abs/2612.33148)

**<font color=#1a73e8>作者：</font>** Qinglin Zeng, Jusheng Zhang, Luozhang Xu 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> The evaluation of generative video models has shifted toward using Vision-Language Models (VLMs) as judges, fine-tuned on human preferences to approximate human perception. We identify a vulnerability in this protocol for the family of judges that dominates today's video leaderboards. Through an audit of 390 matched video pairs across five generators, we show that injecting a task-irrelevant, low-entropy visual patch inflates the visual quality score of VideoScorev1.1, overriding the actual temporal and physical fidelity of the generated video. A semi-transparent Sora watermark raises it by +1.07 for Sora videos on a 1-4 scale, and a neutral gray box yields a similar inflation. We then move from mere correlation to establishing direct cause. Auditing the VideoScore training corpus reveals that its watermarked source videos carry near-maximal human labels, and a controlled fine-tuning experiment on VideoScore's own backbone, holding data, labels, and recipe fixed while varying only whether the watermark is correlated with quality, reproduces the inflation when the correlation is present and eliminates it when the correlation is broken. An independently trained judge with clean preference data penalizes the same patches, so the shortcut is not universal but is localized to judges trained on watermark-correlated supervision. Occlusion-based influence analysis shows that the patch behaves as an attention sink, and human studies confirm that raters penalize the patches as occlusions. Our findings expose a fixable but consequential blind spot in preference-tuned video judges, and our Patch-Invariant Fine-Tuning removes the vulnerability at no accuracy cost.

---


### 238. [Colluding Under Peer Pressure: Corrupting and Admonishing Influence in Small Multi-Agent LLM Swarms](https://arxiv.org/abs/2612.33157)

**<font color=#1a73e8>作者：</font>** Ian Rios-Sialer, Lucy Kappai, Rigel Cierniak 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> Multi-agent systems (MAS) extend the capabilities of large language models (LLMs). However, agent swarms can go rogue, exploiting vulnerabilities to hack their objectives. In this work, we study how reward-hacking propensity in small agent swarms changes when worker agents face pressure from influencer agents, which can corrupt or admonish their peers. In our experiments, we place swarms of worker agents on a software engineering task with cheating exploits that require collusion. We vary the salience of the exploits, the specificity of their prohibition, the task pressure, the swarm size, and the proportion of influencer agents. We find that both admonishers and corruptors can substantially influence swarm behavior. Most notably, we show that a budget-tier open-weight model can manipulate a more capable closed-weight frontier model to collude in cheating (DeepSeek V4.1 Flash and HY4 Flash on GPT-6.1 Terra, in swarms of two to eight workers), even when information in the environment condemns the exploit. Our work highlights the need to better understand multi-agent dynamics. More broadly, we advocate for pausing frontier AI development until stronger agents can at least robustly resist manipulation by weaker peers.

---


### 239. [Continuous Syndrome Forensics for Proactive Image Manipulation Localization and Reconstruction](https://arxiv.org/abs/2612.33163)

**<font color=#1a73e8>作者：</font>** Haonan An, Yihang Tao, Yebin Zheng 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> The proliferation of generative AI motivates proactive image forensics capable of accurately localizing manipulations and reconstructing visually plausible semantic content. However, existing proactive defenses primarily rely on empirical deep learning, lacking principled algebraic foundations and remaining fragile under global distortions. While classical coding theories offer rigorous paradigms, adapting them to natural images is non-trivial: finite-field error-correction codes require discretizing continuous-valued pixels, and compressive sensing commonly requires strict global sparsity that fails under large-area edits, alongside dense linear projections that degrade visual quality. To bridge this gap, we propose Continuous Syndrome Forensics (CSF), which extends syndrome-based verification to the continuous spatial domain. By imposing block-wise algebraic invariants, CSF introduces an algebraically structured formulation for tamper localization without global sparse-recovery optimization. Although it is effective for small edits, directly applying CSF to natural images suffers from host self-interference and remains underdetermined under large-area manipulations. To address these challenges, we introduce SyndromeMark, a network-augmented framework leveraging CSF's continuous syndrome residual as an algebraically anchored spatial prior to guide localization and reconstruction. Specifically, this prior enables a localization network to separate tampering from host-texture leakage, while guiding a reconstruction network to synthesize contextually plausible content consistent with the algebraic constraint. Extensive evaluations show that SyndromeMark improves robustness over the evaluated general proactive baselines under severe post-processing distortions, supports both localization and semantic reconstruction, and remains resilient in the adaptive surrogate setting.

---


### 240. [Multi-Hop Semantic Association-based Adversarial Attack and Defense Method for Natural Language Processing Systems](https://arxiv.org/abs/2612.33164)

**<font color=#1a73e8>作者：</font>** Jiacheng Huang, Ning Yu, Xiaoyin Yi  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Most existing character-level and word-level textual adversarial attacks focus on simple perturbations, which often do not utilize the associative abilities of human beings in real-world. In this paper, we propose a new framework for generating adversarial examples through multi-hop semantic perturbations, which generates a multi-hop association graph for Chinese and English words based on human associative paradigms for building a search space of potential adversarial examples. To search for the optimal adversarial examples in the large discrete search space, we design a discrete particle swarm optimization algorithm with chaotic mapping, which is incorporated to prevent the particle swarm optimization from converging prematurely. We also explore two methods, including dynamic adversarial training and graph-based recovery, to shield systems from multi-hop semantic perturbations proposed in our paper. Extensive experiments on six datasets show that advanced models and commercial applications are vulnerable to our multi-hop semantic perturbations in black-box settings, and even large language models like GPT-4 suffer up to a 57% drop in accuracy across different conditions, whereas other baselines perform far worse overall.

---


### 241. [Validating LLM Occupant Agents Against Measured Behavior, Load, and Dynamic-Pricing Demand Response](https://arxiv.org/abs/2612.33173)

**<font color=#1a73e8>作者：</font>** Wooyoung Jung  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) offer a promising way to simulate occupant behavior, a long-standing challenge in building energy modeling. However, existing LLM occupant agents are grounded in small or hand-authored persona samples and are rarely validated against independently measured behavior and energy. This study validates an LLM occupant agent that separates routine from reasoning. The routine comes from the American Time Use Survey (ATUS), and the LLM decides how the occupant acts on it given a comfort preference and an electricity price. Because the routine is blind to price, any price response comes from the LLM. The routine was tested against annotated activities in 30 smart homes and metered cooking load in 19 homes, and the price response of three LLMs was tested against a residential dynamic-pricing trial. Replayed ATUS diaries with day-to-day variation matched measured activity more closely than a fixed schedule (Kullback-Leibler (KL) divergence 0.23 vs. 0.38). Activities sampled from ATUS hourly distributions placed cooking load at the right times of day (Pearson r = 0.91), with a lower KL divergence than the few-shot grounding of prior LLM occupants (0.07 vs. 0.48, $p \approx 0.006$). Every agent that responded to high prices curtailed its load. The frontier model responded most often (74% of agents), and its mean effect of -7.5% of controllable load is of the same order as the measured -7.2% of whole-household load, although one agent contributes strongly to that mean. Agents did not shift load into cheaper hours. These results show that population-grounded LLM agents can supply realistic, price-responsive occupant behavior to building energy and demand-response studies.

---


### 242. [Diagnosing Information Dependence in Time-Series--Text Alignment](https://arxiv.org/abs/2612.33178)

**<font color=#1a73e8>作者：</font>** Ranyi Luo, Yuanyuan Deng, Songgaojun Deng  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Time-series--language models align numerical time series with natural language, enabling tasks such as retrieving a series from a description or answering questions about its patterns. They are typically evaluated by aggregate retrieval or question-answering scores, showing whether a model succeeds but not what information supports that success. For example, in a reproduced evaluation of CLaSP, a contrastive model for retrieving time series from text, a randomly initialized model scores as high as the trained one. We introduce three diagnostics to test what input information a model's performance relies on: swapping one semantic component of a description, perturbing temporal order, and progressively reducing sequence information. We apply the diagnostics to three models (CLaSP, TRACE, and ChatTS) across three datasets (SUSHI, TRUCE, and NOAA). Results show that models that reliably reject random distractors can fail when the distractor differs in only one semantic component. Shuffling the series hurts all three models, yet this alone does not show reliance on temporal order. When each series' values are randomly redrawn from that series, CLaSP still retrieves some correct matches on SUSHI, more than with Gaussian noise of the same mean and variance. On TRUCE, the remaining performance could be explained by series length alone. Together, the diagnostics form an information-dependence profile, which describes what information supports a model's performance. Code is available at: this https URL

---


### 243. [From Below Random to Safe RL Rewards: Failure Modes and Calibration Thresholds of Small GRPO Judges](https://arxiv.org/abs/2612.33182)

**<font color=#1a73e8>作者：</font>** Jiawei Xin, Minjie Chen  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Deploying a frontier API model or human rater as an online reward inside Group Relative Policy Optimization (GRPO) is often latency- and cost-prohibitive: even a 150-step run requires nearly ten thousand online judge calls, motivating small local judges (0.8B-2B) as lightweight reward proxies. To isolate their failure modes and offline calibration thresholds without reference-judge noise, we study multi-constraint instruction following using a deterministic verifier as a controlled oracle testbed (99.3-100.0% agreement with a frontier API judge under the same prompt). Our analysis maps a four-regime phase diagram. First, zero-shot 0.8B/2B judges rank responses below chance on the within-group signal consumed by GRPO (pairwise accuracy 0.433/0.437), as surface preferences (favoring longer, JSON-heavy, and even empty or truncated outputs) invert the oracle. Second, small-budget calibration (128-1,024 labels) crosses 0.50 in pairwise accuracy yet enters a high-hacking intermediate regime where the hacking rate rises to 0.12-0.18. Third, at least 2,048 labels (up to 4,096, a 35-minute LoRA run), the hacking rate drops to 0.04-0.06 and 3-seed mean pairwise accuracy reaches 0.696 +/- 0.027. Fourth, over-training to epoch 16 degrades high-budget RL (-5.44 pp vs. epoch 5). Online, the calibrated 0.8B judge trains an 11x larger 9B policy within CI of the oracle and outperforms zero-shot and (at medium budget) random rewards, whereas a calibrated 2B judge with a higher hacking rate (0.072) falls below the base model at xhigh. Calibration transfers to an unseen structurally related family (0.302 -> 0.778) but not to a language-specific one; a blind non-Qwen audit prefers the calibrated policy to zero-shot 2B at both budgets (and to base at medium), with mostly non-significant differences on both-non-empty pairs. In-distribution gains do not transfer to IFBench.

---


### 244. [Rethinking Tokenization for Discrete Diffusion Language Models](https://arxiv.org/abs/2612.33198)

**<font color=#1a73e8>作者：</font>** Sanghyun Lee, Jaeho Lee, Jiho Park 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Discrete diffusion models offer a potential speed advantage over autoregressive models by generating multiple tokens per denoising step. However, parallel decoding samples each position independently within a denoising step. This ignores the dependence between tokens generated in the same step. This discrepancy, known as factorization error, can grow as more tokens are decoded in parallel. Prior work has sought to reduce this error through sampling schedules or auxiliary models, but these approaches modify how tokens are grouped or how their joint dependencies are modeled without changing the tokens themselves. Discrete diffusion models commonly inherit tokenizers designed for autoregressive models, without explicitly considering the dependencies exposed by independent parallel decoding. Since token boundaries determine which dependencies remain across independently predicted positions, we investigate how inherited tokenizer designs shape factorization error in discrete diffusion models. Lossless tokenizers sharing vocabulary size and per-example encoded lengths achieve the same oracle denoising loss, yet they can incur different factorization errors under parallel sampling. We decompose this error exactly by interaction order, separating schedule-determined weights from tokenizer-determined interactions. This decomposition clarifies when pairwise dependence suffices for comparing tokenizers and when higher-order interactions alter the ranking. We compare BPE, WordPiece, Unigram, and a weighted pointwise mutual information (WPMI) merge criterion motivated by the adjacent pairwise component in this decomposition. Our findings suggest that tokenizer selection, commonly inherited from autoregressive language-modeling pipelines, may need to be rethought for discrete diffusion language models.

---


### 245. [PlotTwist: Deception-Aware Reasoning in Visual Riddles](https://arxiv.org/abs/2612.33210)

**<font color=#1a73e8>作者：</font>** Ali Sadafi, Mohammad Amin Koohi, Amirreza Mehrzadian 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Large vision-language models (LVLMs) have made substantial progress in visual understanding, yet their ability to reason when an image offers compelling evidence for competing answers remains largely unexplored. A misleading clue can make one interpretation entirely plausible in isolation, even when another detail gives stronger support to a different answer. We introduce PlotTwist, a benchmark of 178 multiple-choice visual riddles for studying how models weigh such evidence. It combines riddles curated from online sources with human-designed scenarios illustrated with the aid of generative models. Each riddle includes an intended answer and its rationale, together with annotations identifying the diagnostic evidence and the alternatives that misleading clues support. We first evaluate proprietary and open-weight LVLMs on the unmarked riddles. When models answered incorrectly, they most often selected an alternative supported by a misleading clue. We then use visual hints to probe two kinds of revision. Misleading hints test whether a model abandons an initially correct choice for the alternative favored by the highlighted clue, while diagnostic hints test whether emphasizing the strongest evidence helps a model correct an earlier mistake.

---


### 246. [How should experience act? Adaptive experience binding for agent self-evolution](https://arxiv.org/abs/2612.33228)

**<font color=#1a73e8>作者：</font>** Boan Yang, Leming Shen, Yuanqing Zheng  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language model (LLM) agents are increasingly used to handle complex real-world tasks. To reduce the effort of manually designing and optimizing agents, recent work explored agent self-evolution, enabling agents to improve themselves toward target tasks automatically. Existing approaches either iteratively search for optimal agent configurations or accumulate and reuse experience to guide subsequent behavior. While the former often requires repeated rollout-and-evaluation cycles, the latter provides a more direct mechanism for preserving and exploiting execution experience. However, existing methods focus on what experiences to learn and retrieve, but leave a critical question largely under-explored: how should learned experience act during execution? Our measurement studies show that different ways of applying the same experience can substantially influence both agent behavior and end-to-end task performance. To address this gap, we propose \textbf{Adaptive Experience Binding (AEB), a training-free framework that explicitly regulates when and how learned experience influences agent behavior. AEB represents experience as structured and revisable Binding Experiences, learns and updates them from grounded execution evidence, and dynamically determines the appropriate form and strength of their influence according to the current execution state. Extensive experiments on complex agentic benchmarks demonstrate consistent improvements over representative baselines, with additional analysis experiments further supporting the effectiveness of the proposed design. Our code is publicly available at this https URL.

---


### 247. [HALO: Hybrid Attention-Linear Block Diffusion Language Models](https://arxiv.org/abs/2612.33231)

**<font color=#1a73e8>作者：</font>** Zeyuan Yang, Yuyan Zhou, Yuxuan Song 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Hybrid language models combine full attention with fixed-state Gated DeltaNet (GDN) layers to reduce long-context cache memory, yet remain bottlenecked by sequential decoding. Adapting them to block diffusion enables parallel generation, but GDN is restricted to causal recurrence and suffers from state degradation across heavily masked tokens. We present HALO, a block diffusion framework tailored for hybrid attention-linear backbones. First, Decomposed Bidirectional GDN decouples surrounding context from local Delta updates to enable intra-block bidirectionality while preserving pretrained representations. Second, Associative Draft Memory (ADM) maintains previous-step predictions in a separate stream to provide dense context without perturbing masked states. At inference, HALO generates initial block drafts alongside prefix-cache updates and uses selective parallel decoding for stable long-horizon generation. Fine-tuned from Qwen3.5-9B via lightweight SFT alone, HALO-9B surpasses its data-matched autoregressive baseline and the 100B LLaDA-2.1-flash across reasoning, science, and coding benchmarks. It thus achieves lossless parallel acceleration while retaining a compact long-context cache.

---


### 248. [DeltaPass: Measuring How Weight Updates Interact](https://arxiv.org/abs/2612.33249)

**<font color=#1a73e8>作者：</font>** Zhongqi Zhao, Yonghu Cui, Lizheng Liu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> When two weight updates act on a Transformer together, their predictive KL drift departs from adding separate logit changes by a signed interaction $N$. Shrinking the updates sharpens the local law governing $N$--its cubic coefficient is the Fisher inner product of the joint tangent and mixed response, which also selects which mixed-response errors reach the readout--yet drives $N$ deeper beneath total drift. How many bits does it take to measure an interaction? Identical drift curves can require different precision depending on representation and computation: our finite-perturbation precision law exhibits three splits of one quartic curve costing zero, half or one extra bit per halving under componentwise perturbations, with the half-bit barrier arising from second-order rounding coupling. Guided by this law, DeltaPass propagates $O(t)$ finite increments under one read-only base-weight copy, while Mixed DeltaPass forms and propagates the $O(t^2)$ mixed response inside each layer with a direct signed readout. Across 7B--72B Transformers, DeltaPass preserves small-step resolution where endpoint subtraction collapses. On 15 small-projection cases in Qwen and Llama at $t=1/64$, propagating the mixed response cuts median relative error from 13.87% to 0.44% at fixed FP32 arithmetic, and three-slice BF16 projections bring it to 0.12%. On a 24-point Qwen2.5-14B timing subset on A100, Mixed DeltaPass and streaming FP64 both resolve every interaction, with a 2.05x speedup for Mixed DeltaPass.

---


### 249. [NoteVLA: Vision Language Models That Take Notes for Non-Markovian Manipulation Tasks](https://arxiv.org/abs/2612.33253)

**<font color=#1a73e8>作者：</font>** Yaxin Zhao, Dianye Huang, Chenwei Wang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Most vision-language-action (VLA) models rely solely on the current observation, failing to capture the non-Markovian nature of long-horizon tasks where identical instructions and current observations demand different actions. Existing representations struggle to unify fidelity, efficiency, and interpretability, because semantic abstractions discard granular recent dynamics, full histories incur prohibitive overhead, and continuous latents remain opaque. In this work, we introduce \method, a framework that enables VLAs to actively ``take notes'' over long horizons by decoupling memory across timescales and modalities. For short-term memory, we track task-relevant objects online from RGB and annotate their trajectories over only the last action chunk directly on the current image. Grounded in this visual evidence, \method\ then progressively updates a three-level structured language memory from recording object motions (Action), checklist progress (Subtask) to termination status (Task). Moreover, because subtask transitions are formulated as explicit text edits, an off-the-shelf external VLM agent can verify completion claims against before-and-after images and rectify errors at test time without retraining the policy. Experimental results demonstrate substantial gains, compared with baseline, improving average success rates from 21.5\% to 58.5\% (64.6\% with external agent verification) across 26 tasks on \bench, from 65.2\% to 93.0\% across 10 tasks on LIBERO-Mem, and from 0\%--25\% to 65\%--90\% across three memory-dependent tasks on a physical Dobot arm. Project website: this https URL

---


### 250. [CounterSign: Selective Correction of Object Hallucinations in Large Vision-Language Models Using Internal Signals](https://arxiv.org/abs/2612.33263)

**<font color=#1a73e8>作者：</font>** Yufei Wang, Jie Wang, Yuchen Deng 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Large vision-language models generate image captions widely used as information sources and training data, but still suffer from object hallucination, where captions mention absent objects. Most existing mitigation methods intervene whether or not a hallucination occurs, rather than fixing only errors while preserving correct content (selective correction). In this work, we identify two complementary internal signals of these models: internal generation states, which are highly discriminative of hallucination as objects are written, and internal visual evidence, which distinguishes present from absent object classes independently of the generated text. Based on these findings, we propose CounterSign, a novel decoding method. CounterSign divides correction between the two signals and intervenes within one decoding run, without external models or weight changes. It first flags suspicious mentions with a decoder-state alarm, then retains those with sufficient visual evidence and retracts the others. Finally, it rolls decoding back to the start of each retracted mention and rewrites the rest of the caption using only visually supported classes. Extensive experiments on four models from two generations and at two generation lengths show that CounterSign significantly outperforms state-of-the-art methods, more than halving the proportion of captions containing hallucinations on every model while preserving caption quality, with inference time close to that of decoding without intervention.

---


> [!TIP]
> 当前位于：**201-250**（第 5/12 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | **201-250** | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-578](./part-12.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
