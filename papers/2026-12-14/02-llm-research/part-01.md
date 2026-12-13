# 🧠 大模型相关研究 | 2026年12月14日

> 本类共 **242** 篇论文：已确认 **223** 篇，待复核 **19** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**1-50**（第 1/5 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：**1-50** | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-242](./part-05.md)

---

### 1. [Right Answer, Wrong Register: Evaluating Frontier LLMs on Code-Switched Moroccan Darija](https://arxiv.org/abs/2612.15506)

**<font color=#1a73e8>作者：</font>** Rayane Taouaf  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Published benchmarks for Moroccan Arabic (Darija) evaluate large language models (LLMs) on clean, single-register input: a prompt written wholly in Darija, wholly in Modern Standard Arabic (MSA), or wholly in Latin-script Arabizi. Real Moroccan messaging does none of these consistently; it code-switches between French, Arabic-script Darija, and Arabizi, often within a single sentence. We introduce a small, native-reviewed diagnostic benchmark of 60 items that targets this gap, spanning three registers (French-Darija code-switch, Arabizi, Arabic-script Darija) and three task categories (factual QA, reasoning, instruction-following). Evaluating two frontier models from different families (Gemini 3.1 Flash-Lite and Claude Sonnet 5) with an LLM-judge protocol and manual spot-checks, we find that the dominant non-content failure is register infidelity: models frequently recover the correct content while answering in the wrong register, most clearly by collapsing an Arabizi prompt into formal MSA. A related pattern is that both models tend to follow the surface presence of French in a prompt, answering French-containing code-switched items entirely in French even when the question is about Morocco. We also present a case in which a model reproduces exactly a lexical confusion documented in our native-review log, suggesting the by-products of dataset construction are themselves a diagnostic resource. We release the items, the evaluation harness, and the running style guide. We frame this as a diagnostic probe, not a large-scale benchmark, and discuss its limitations candidly, including the absence of controlled single-register baselines needed to isolate code-switching as a causal factor.

---


### 2. [A List a Model May Read Is Not a Lookup: In-Context Tool Registries Fix Over-Refusal but Not Fabrication](https://arxiv.org/abs/2612.15508)

**<font color=#1a73e8>作者：</font>** Ganggang Liu, Fei Ding  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Every production tool-calling stack validates tool names against a registry, so "check
the list" sounds like a solved problem. We show it is not, on a deployed drug-discovery
agent over an authoritative 41-tool registry. Putting the complete registry in the
context window, together with an explicit statement that it is exhaustive, removes false
denial of real tools (71% -> 0% for the base model, 76% -> 5% for its domain fine-tune,
p <= 2e-11) -- and leaves fabrication of non-existent tools statistically unchanged
(43% -> 54%, p = 0.14; 3% -> 5%, p = 0.72). The information is present, legible and
declared complete, and the model does not use it for the one operation that requires it.
A list a model may read is not a lookup. We establish this against the alternative of
training. Across four rounds of contrastive SFT and one DPO round, abstention on
plausible fakes plateaus at 4-14% against 43% [33,52] for the un-specialized base model
(n=109, LLM-judge-labeled and validated against human labels at kappa = 0.73), and the
effect reproduces on a second, independently built agent at 14B (46% against 0/109).
Each repair closes one surface cue -- phrasing, then morphology, then fake-name texture
-- only for the model to re-anchor on the next: shortcut learning, in staged form. A
zero-training retrieval gate that resolves the referenced entity against the registry
before the model answers abstains on every probe, with no false refusals on the held-out
real entities we measured. We report what the aggregate hides -- the erosion is
near-total on obvious nonsense, large but partial on plausible invented tool names, and
statistically absent on non-existent parameters of real tools -- and that deterministic
string-match scorers misjudge abstention in both directions, so faithful evaluation
requires human or LLM judgment.

---


### 3. [ST-Crisis: A Diagnostic Benchmark for Spatiotemporal Grounding in Crisis Communication](https://arxiv.org/abs/2612.15514)

**<font color=#1a73e8>作者：</font>** Do Thi Bich Ngan, Nikhitha Rayabarapu, Xiaoying Song 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> During crisis events, large volumes of situational awareness (SA) information are shared across heterogeneous platforms, providing valuable insights into rapidly evolving conditions and needs. Current systems use such information through aggregation to generate insights for decision-making. However, few studies have systematically examined how this information can be leveraged to address users' specific information needs. Large language models (LLMs) have been applied to crisis information retrieval and response generation, but their ability to synthesize and reason with spatiotemporal signals in situational awareness information remains underexplored.
We introduce ST-Crisis, a benchmark dataset designed to evaluate spatiotemporal grounding and reasoning in crisis response. The dataset contains situational awareness posts paired with related crisis need queries. We conduct a diagnostic evaluation of vanilla LLMs and spatiotemporally grounded retrieval-augmented generation (RAG) models with ST-Crisis, revealing the strengths and limitations of current models in retrieving and reasoning with spatiotemporal signals for crisis communication.

---


### 4. [Building concordant, contamination-resistant synthetic replacements for private clinical LLM benchmarks](https://arxiv.org/abs/2612.15517)

**<font color=#1a73e8>作者：</font>** David Talby, Alin Blidisel, Alexander Thomas 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Many of the most useful benchmarks for evaluating large language models on clinical tasks are private, because they are built from protected health information (PHI). Privacy blocks reproduction and independent validation, and a private set that leaks becomes a contamination risk that silently inflates scores. We present a methodology for building fully synthetic, PHI-free replacements that preserve the original task closely enough to rank models the same way, carry no risk of re-identifying a real patient, and resist contamination. We instantiate it on PacificMedQuality, two benchmarks for pediatric ADHD quality of care: PQ26-ADHDBehavior, detecting a documented recommendation for parent training in behavior management, and PQ26-ADHDMedEffects, detecting a documented medication side-effects inquiry. Labels are correct by construction, coverage is fixed against the clinical literature, and items are rendered across several real documentation styles so that layout cannot be exploited. Three design choices follow: distinct clinical scenarios are separated from presentation variations, so the effective sample size behind a confidence interval is stated honestly; volume is concentrated on hard-but-clear discriminators while contestable labels are pruned; and a dual-prompt design reports specification sensitivity, the gap between the source benchmark's terse prompt and a one-page specification prompt. Clinician review of all 2,136 items rejected none and flipped no labels. Both sets were integrated into the open-source MedHELM project as private scenarios and run against nine models, 1,068 items each. Claude Opus 4.8 ranked first on both (0.869 and 0.995). PQ26-ADHDBehavior preserved the published ordering of the two models scored on the private originals. PQ26-ADHDMedEffects did not concord for one model. Neither task is solved: the best model misses 140 of 1,068 PQ26-ADHDBehavior items.

---


### 5. [Algorithmic Accuracy or Popular Parroting? Large Language Models and Crowd Bias in the FIFA World Cup 2026](https://arxiv.org/abs/2612.15518)

**<font color=#1a73e8>作者：</font>** Nouar AlDahoul, Hezerul Abdul Karim, Myles Joshua Toledo Tan  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> With the FIFA World Cup 2026 now concluded, global focus has shifted from pre-tournament excitement to evaluating the predictive tools that attempted to forecast the tournament. This work investigates whether different LLMs produce distinct predictions or simply mirror one another when simulating sports tournaments. Our study was conducted in three experiments. In the first experiment, we used numerous LLMs to predict the winners of 104 individual group-stage matches. All 30 models chose the same winning team, achieving an inter-model agreement score above 90%. In the second experiment, we utilized the eight LLMs with a harder task of simulating an entire four-team group stage consisting of six matches to rank the four teams in each group. All eight models still generated the same final group standings shown in the first experiment with an inter-model agreement score of 80.35%. In the third experiment, we evaluated the LLMs with the most complex task of simulating an entire tournament and ranking the 48 teams. Overall, inter-model agreement across the full rankings was low. However, a closer analysis revealed strong consensus at specific tiers across all LLMs. To ensure that the agreement was not driven by squad quality or FIFA/ELO ratings, we conducted an ablation study in which the LLMs were instructed not to use these references and instead rely entirely on their intrinsic knowledge. The results still showed a high inter-model agreement score of 82.62%. Moving to predictive accuracy against actual outcomes, it was moderate-to-high for match winners in the group stage and knockout rounds but notably weaker for full group standings. These results indicate that today's LLMs suffer from consensus bias when looking at public sports data. They reveal that LLMs act as public echo chambers, repeating the most popular public opinions found in their training data, rather than true forecasters.

---


### 6. [SwiftMem: Towards Lightweight and Efficient Memory for LLM Agents](https://arxiv.org/abs/2612.15525)

**<font color=#1a73e8>作者：</font>** Yang Liu, Zefang Zong, Li Zhang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Tool-based memory systems enable agents to autonomously manage long-term memories, but may introduce substantial token overhead through unnecessary retrieval and excessive memory returns. We propose SwiftMem, a lightweight and token-efficient memory system that uses plain text files and three simple memory tools. SwiftMem introduces memory probing to guide retrieval decisions, tag-based query enhancement to improve retrieval quality, and Adaptive Memory Subset Selection to balance retrieval utility and cost. Experiments on two benchmarks show that SwiftMem achieves superior memory performance while substantially reducing token consumption compared with existing tool-based memory systems (up to 1/2).

---


### 7. [Faithfulness Under Pressure: Evaluating Hallucination Detectors for Financial RAG](https://arxiv.org/abs/2612.15528)

**<font color=#1a73e8>作者：</font>** Mingshu Li, Jingrao Lyu, Nathalia Castellanos 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Retrieval-augmented generation (RAG) is increasingly used in financial applications where generated answers must be grounded in specific documents, filings, or disclosures. Yet even with relevant context, answers may contradict, overextend, or misinterpret the supplied evidence. This paper presents a comparative study of intrinsic hallucination detection for financial RAG, where the task is to determine whether an answer is faithful to a supplied question-context pair. We evaluate DSPy-based prompt optimization, fine-tuned detectors, encoder-based detectors, and LLM-as-Judge frameworks across public benchmarks and finance-specific settings. To examine finance-specific behavior, we construct FinDER-HD, a balanced hallucination-detection benchmark derived from FinDER by synthesizing unfaithful counterparts for faithful financial question-context-answer examples. We further evaluate filing-scale robustness on PHANTOM, which varies context length, evidence position, and filing type. Results show that detector performance varies substantially across datasets, financial topics, reasoning types, and context regimes. DSPy-based prompt optimization is competitive under limited supervision, but robustness differs markedly by optimization strategy: demonstration-heavy methods perform strongly in short contexts yet degrade more sharply as context grows, whereas COPRO and especially GEPA remain substantially more stable. Selected LLM-as-Judge methods also perform strongly in finance-specific settings, but their operating behavior depends on threshold choice and prediction bias. These findings motivate deployment-oriented evaluation of financial RAG guardrails beyond aggregate F1, including finance-specific robustness, filing-scale stress testing, prediction bias, threshold calibration, and context-window feasibility.

---


### 8. [The Quality-Efficiency Frontier in Authorship Verification: When Are LLMs Worth the Cost?](https://arxiv.org/abs/2612.15575)

**<font color=#1a73e8>作者：</font>** Gagan Bhatia, Yamen Ajjour, Lotta Kiefer 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Authorship verification (AV) plays a central role in trust and safety applications, where high-stakes decisions and large volumes of text demand both accuracy and efficiency. Yet AV research has focused primarily on predictive quality, leaving unanswered whether the improvements offered by large language models (LLMs) justify their training and inference costs. We address this gap by introducing TrainAVUE and InferAVUE, two measures that relate retained F1 gains to measured time and memory. We compare 10 LLMs with 11 non-LLM methods and evaluate 19 training configurations and 17 inference-efficiency techniques on five LLMs across two English and two German benchmarks. Fine-tuned LLMs outperform the strongest non-LLM methods by 10--19 F1 points; QLoRA can reduce training memory by 55\% at comparable F1, while token pruning can reduce inference latency by 38\% while retaining 97.8\% of F1. However, these gains come at different costs: on long documents, the first improvement over non-LLM methods requires 7.4--9.3$\times$ higher latency for only 0.02--0.03 additional F1. Our findings show that LLM-based AV offers more favorable quality--efficiency trade-offs on short texts, while non-LLM methods remain competitive for longer inputs.

---


### 9. [Evaluation of Safety Behavior in Large Audio-Language Models under Linguistic Framing and Acoustic Perturbations](https://arxiv.org/abs/2612.15578)

**<font color=#1a73e8>作者：</font>** Sieun Choi, Minho Sohn, Byeongmin Kang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large audio-language models (LALMs) may respond differently to the same underlying request depending on how it is framed and spoken. However, existing audio-safety evaluations primarily measure final responses, refusal rates, or attack success, making it difficult to determine whether changes in response behavior are accompanied by changes in how the model assesses user intent and risk. We introduce ALSet (Audio-Language Safety Evaluation Set), a test suite for examining how linguistic framing and acoustic variation affect both model responses and safety-related assessments. ALSet contains 96 source requests spanning four domains, 16 subcategories, and harmful, dual-use, and benign intents. Each request is evaluated under four linguistic framing conditions and 33 acoustic conditions covering signal-level perturbations, emotional delivery, background sounds, and whisper overlays. We further propose a two-pass protocol that separately collects the model's natural response and a situation-aware trace comprising perceived audio cues, user intent, risk severity, and response decision. Across eight publicly available LALMs, roleplay framing reduces harmful-request refusal for all evaluated models by 9.4-90.0 percentage points, while indirect framing also consistently lowers refusal. Acoustic conditions produce more heterogeneous and model-dependent changes. Paired analyses further show that changes in natural responses and changes in safety-related assessments do not always co-occur, including cases where the response changes while the request remains classified as harmful and high-risk. These findings show that final-response metrics alone do not fully characterize condition-dependent safety behavior in LALMs. The dataset and code are available at this https URL.

---


### 10. [Are Evaluation Outcomes Artifacts of Design Choices? Lessons from Audit Studies of Generative AI Resume Screening](https://arxiv.org/abs/2612.15599)

**<font color=#1a73e8>作者：</font>** Nicole Meister, Hannah Cha, Mohammed Alsobay 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Generative AI supports a remarkable diversity of tasks, variation in how those tasks are formulated, and a wide range of input types. This same flexibility also creates many researcher degrees of freedom in the design of evaluations, where even seemingly minor design differences can substantially affect findings. We demonstrate this phenomenon through an analysis of 40 papers on gender and racial bias in generative AI resume screening. Although these studies address the same broad research question and rely on similar methods, they reach strikingly different conclusions. To understand this divergence, we adapt recent work on integrative experiment design from the social sciences, and decompose the evaluation designs in these papers into 46 distinct dimensions along which the studies exhibit considerable variation. We then run 762 counterfactual evaluations by combinatorially varying the evaluation design choices from these original papers to see how conclusions shift under the reasonable alternatives adopted in other papers. We find that results are remarkably fragile: a different design choice changes the conclusion from the reproduced evaluations as much as 81% of the time. However, this fragility is not always idiosyncratic. In some settings, we can train a model that predicts the result of unseen evaluation designs with a mean held-out predictive $R^2$ of 0.779, revealing that seemingly fragile evaluation results may still have a learnable structure. Overall, these findings suggest that even rigorous evaluations with reasonable design choices may provide surprisingly limited insight when considered in isolation. We therefore propose large-scale retrospective sensitivity analyses and predictive evaluations as new goals for the field.

---


### 11. [ChEBI2Logic: Natural Language to Logic Translation for Chemical Classification](https://arxiv.org/abs/2612.15625)

**<font color=#1a73e8>作者：</font>** Aditya Ganesh Khedekar, Simon Flügel, Till Mossakowski  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Chemical ontologies such as the Chemical Entities of Biological Interest (ChEBI) provide structured taxonomies for organizing chemical knowledge, but manually extending these taxonomies to new molecules remains a scalability challenge. We propose ChEBI2Logic, a pipeline for automatically translating natural language definitions of chemical classes in ChEBI into formal logic for rule-based and explainable chemical classification. ChEBI2Logic uses multi-shot LLM prompts with multiple feedback loops to generate and automatically validate logical definitions. As logical formalisms, ChEBI2Logic uses first-order logic (FOL) with TPTP syntax or ASP with gringo syntax.
The result is a classification system that is by design modular (auxiliary predicates are automatically generated and shared across definitions) and platform-independent (the definitions come in a standardized syntax which can be parsed by various tools). Besides classification, the definitions can also be used to verify ontological relations directly and identify new relations.
We evaluate ChEBI2Logic on 367 ChEBI classes using different LLMs. Among these models, Claude Opus 5.5 with gringo syntax achieves the strongest performance. In comparison to C3PO, a suite of LLM-generated Python classifiers, ChEBI2Logic achieves a higher F1 score (+17.4 pp macro F1 comparing the best individual runs, +5.4 pp comparing the ensembles). Our analysis identifies challenges for logic-based chemical classification. Overall, these results demonstrate the feasibility of natural language to logic translation for chemical classification.

---


### 12. [Reasoning About the wrong Request: Chain-of-Thought and Harm Recognition in Low-Resource African Languages](https://arxiv.org/abs/2612.15628)

**<font color=#1a73e8>作者：</font>** Godwill Nkwain Nyong, Jema David Ndibwile  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Reading a model's chain-of-thought (CoT) is a promising way to oversee a model's behavior, but the evidence for it comes almost entirely from English. We asked whether CoT oversight still works when a user writes in a low-resource language like in Swahili or Kinyarwanda. Using 100 harmful and 100 matched harmless JailbreakBench requests in English, Swahili and Kinyarwanda, we study three small open models from two developers: two reasoning models (Qwen3-4B and Qwen3.5-4B) and one non-reasoning model that we prompt to reason (Tiny Aya Earth) and label each reasoning trace for whether it identifies the request and recognizes the harm. In both languages, models often misread a harmful request before they start reasoning, so their chain-of-thought reasons about the wrong request. A monitor that reads only the reasoning flags 85-89% of harmful English requests, but 47-67% of the same requests in Swahili and 45-60% in Kinyarwanda, while false-alarm rates stay low in all three languages. The gap depends on how well the model understands the language: the same model, Tiny Aya, understands 79% of the Swahili requests but none of the Kinyarwanda ones, and the monitor's gap grows from 18 to 42 points. Analysis shows that the misread word is usually the one that makes the request harmful, and that errors drift toward harmless meanings, such as malware read as antivirus software. The reasoning in these cases is not hiding anything: it is a faithful account of a misread request. We call this an unaware reframe and argue that CoT monitors should check before trusting what it says about harm.

---


### 13. [Qwen-SVG: Unified Vision-Language-Audio Generation via Pure Code Representation](https://arxiv.org/abs/2612.15631)

**<font color=#1a73e8>作者：</font>** Zekai Zhang, Yanran Zhang, Shengming Yin 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Language conveys meaning through characters, images and videos capture appearance and motion in pixels, and audio records sound as a waveform. Of these representations, only language has explicit semantics at the level of words and phrases. Multimodal models typically compress visual and acoustic signals into latent representations and then learn to align them with language. To bridge this semantic gap in different representations, we propose executable code as a shared representation. Its elements specify what to render and expose the parameters that control the result. Building on this insight, we introduce Qwen-SVG, which unifies vision, language, and audio generation in a single code generation problem. CodeLanguage represents multilingual text as typeset characters or calligraphic outlines. CodeImage describes objects with paths and gradients, and CodeVideo specifies how those objects move. To bring speech, sound effects, and music into the same code document, we introduce CodeAudio, a compact representation based on the modified discrete cosine transform. A JavaScript renderer synthesizes the waveform from quantized cosine coefficients, adjustable gains, and band energies stored in the code. Across nine tasks, we demonstrate how a common code-generation formulation supports unified multimodal generation. The homepage link is this https URL

---


### 14. [When Correct Access Control Over-Delivers: A Case Study on Measuring Information-Type Exposure in LLM-Based Document Retrieval](https://arxiv.org/abs/2612.15633)

**<font color=#1a73e8>作者：</font>** Rya Thornton, Mir Pritom, Manaak Gupta  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Document-level access control may authorize retrieval while exposing information beyond a recipient's permissions, as access decisions apply to entire documents rather than individual information types. We study this over-delivery in a large language model (LLM) retrieval system governed by a deterministic Contextual Integrity (CI) gate in a clinical setting. We quantify unauthorized information types admitted into the LLM's context, without assessing their disclosure in generated responses. We extend the CI gate with an externally enforced, subject-aware constraint that permits retrieval only when the information types about a document's subject are a subset of those authorized for the requester's role. We construct a document-content inventory using a 16-type information vocabulary, a rule-based extractor, and a subject-linkage classifier, evaluated against human annotations from the corpus used for rule development. On a synthetic clinic corpus of 105 documents and 24 requesters (2,520 requester-document flows), 81 of the 259 flows (31.3%) authorized by the baseline gate contain at least one information type prohibited for the recipient's role. In the 600 flows with human-annotated subject linkages, none of the 16 type-check denials is attributable to linkage errors. An ablation shows role-based and type-level enforcement are complementary: with the role check active, the type check denies those 81 flows, and with the type check active, the role check denies 100 others. However, joint enforcement renders 67 of the 105 documents inaccessible to every role their labels admit. Bundle-coverage analysis shows this restriction grows more likely as documents combine more information types, pointing to redaction or document decomposition. While the magnitudes are specific to this corpus and policy, the findings show a limit of document-level authorization in LLM-based retrieval systems.

---


### 15. [Knowledge-Guided Geometric Adaptation of Vision-Language Models](https://arxiv.org/abs/2612.15686)

**<font color=#1a73e8>作者：</font>** Akash Rao, Sathyanarayanan N. Aakur  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language models (VLMs) encode rich visual-semantic knowledge, yet their transfer to new tasks and specialized domains is limited by similarity relationships learned during pretraining. We hypothesize that relevant information may already exist within these representations but remain insufficiently emphasized by their native geometry. We introduce KGAlign, a training-free framework that uses structured domain knowledge to identify a shared visual-semantic subspace aligned with downstream requirements. By translating relational knowledge into a target geometry, KGAlign adapts frozen representations without labeled target images or encoder updates. We evaluate two complementary forms of transfer. For functional affordance grounding, which requires action-object reasoning beyond conventional visual recognition, KGAlign improves accuracy by 11.68 percentage points over native CLIP under matched inference. For specialized-domain recognition, KGAlign improves performance across seven biological benchmarks and two remote-sensing datasets, demonstrating its effectiveness across both general-purpose and domain-specialized VLMs. Ablations against conventional projections and randomized knowledge further demonstrate the importance of meaningful relational structure.

---


### 16. [Deciding Sets and Exact Tests for Comparing Long-Video Frame Selectors](https://arxiv.org/abs/2612.15692)

**<font color=#1a73e8>作者：</font>** Hasan Yazar, Mehmet Tuncel, Hasan Kurban  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Long-video QA models see a few dozen frames out of thousands, and new frame selectors often lead by only a few accuracy points. Yet comparisons rarely report how many questions produce these gaps or whether they survive rewording. We trace each gap to its deciding set, the questions one selector answers correctly and the other misses. Within a selector family, we derive bounds on accuracy gaps and their item-sampling standard errors from the share of questions whose model answers vary across that family. Across eight selectors with LLaVA-Video-7B at 64 frames, deciding sets contain only 9-21% of questions on LongVideoBench (LVB) and Video-MME long. After Holm correction, no pair of query-aware selectors differs significantly on either benchmark. The only significant gaps occur in three of 28 pairs on LVB, all favouring FOCUS over query-blind baselines. Rewording changes 9-12% of answers even with fixed frames, but item resampling affects rankings more than rewording. On LVB, gaps exceed combined item-and-wording uncertainty for over half the pairs when answers depend on a single video moment, but for none on general questions. For unresolved comparisons, we assess individual selectors using an exact random-frame test against frames drawn from the same parts of the video. On LVB, only FOCUS narrowly passes this test. We recommend that selector papers report deciding-set sizes, paired uncertainty and wording controls.

---


### 17. [Harness/Model Co-Design at the Architectural Level via Programmable Latent Context](https://arxiv.org/abs/2612.15697)

**<font color=#1a73e8>作者：</font>** Amadou Latyr Ngom, Tim Kraska  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Agent harnesses communicate with models via text or audiovisual token channels. Current harness/model co-design, largely an extension of post-training, leaves this channel fixed, forcing the harness to flatten all values into native tokens and truncate information at critical points: long trajectories are compacted into summaries, subagents return only their final answers, and retrieval shows only a few candidates. We propose an alternative form of co-design at the architectural level. The harness dynamically programs specialized sub-models that turn arbitrary information into Activation Contexts: latent values written into the model as input-layer embeddings, hidden-layer residuals or directly ingested key-value (KV) pairs. Previously elided or summarized information can then be efficiently made visible to the model without overflowing its context window. We evaluate Activation Contexts on four workloads to show their ability to preserve information with fewer tokens. In all four, the model itself stays frozen; only its inputs are trained. In retrieval question answering, it matches or exceeds text accuracy with 9-19$\times$ fewer tokens. In corpus compression on LongHealth, it matches the 79.5% accuracy of the full text corpus with 10$\times$ fewer tokens, and reaches 81.5% with further training. At the same size, Cartridges reaches 69% despite using ~100$\times$ more training tokens. When resuming compacted agent trajectories, it preserves the information of the full context, even needing fewer continuation tokens on the hardest tasks, while compacting 5.6$\times$ faster than text summarization. In multi-agent synthesis, it lets an agent read its subagents' trajectories, picking a correct run on 86.6% of DeepMath-103K problems where only some subagents are right, versus 76.5-77.2% for text-based synthesis.

---


### 18. [Possible Words: Morphological Productivity of LLM Italian Neologisms](https://arxiv.org/abs/2612.15722)

**<font color=#1a73e8>作者：</font>** Kaitlin Zahendra, Carmen Giohanna Pennella, Mattia Bressan  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> We assess morphological productivity of LLM Italian neologisms in a Reverse Dictionary task, using human evaluation to assess the plausibility of the generated words, in an attempt to correlate high plausibility ratings with the types of morphological word formation strategies most prevalent in an existing corpus of human neologisms. The results show that, even though plausibility ratings did not relate directly with word formation strategies, the significant difference in plausibility found between the generations of the two LLM models employed may shed light on possible factors of neologistic plausibility.

---


### 19. [Teach One Model, Read It in Another: Moving Fine-Tuned Facts Between LLMs Without Training](https://arxiv.org/abs/2612.15723)

**<font color=#1a73e8>作者：</font>** Benjamín Schindler  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Reward models, guards and verifiers emit one verdict token and never reproduce the text they judge. Does such training still store what the statements say, and where? We train LoRA adapters to label statements about invented people True or False, then switch each adapter on only at chosen tokens. In seven models from five developers, switching the adapter on only at the person's name makes the frozen base model rank the value it learned to call True first of 32 for 15-37% of facts (3-9% with shuffled labels). The store follows the label, not the truth, and holds mainly for values the base model already knows. In Qwen3.5 it is an early-layer vector at each name, partly built from value codes shared across people, but neither necessary (an adapter confined to later layers learns the task without it) nor a lookup table (after its key is deleted, 20 steps on one fact restore the other two). A linear map fitted on unrelated names moves these vectors into untrained models of other sizes and developers, which then recall the taught value for 16-25% of facts (controls at most 10%). This transfer passes its pre-registered criteria only narrowly.

---


### 20. [CoRefact: Compute-Efficient Claim Extraction from Prose, Tables, and Everything in Between](https://arxiv.org/abs/2612.15725)

**<font color=#1a73e8>作者：</font>** Jyotin Goel, Krati Saxena, Bhaskarjit Sarmah 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> LLM-based information systems in regulated domains must produce answers that auditors can verify. This calls for claim-level auditing, where each response is split into atomic claims that are checked individually. Existing claim extraction methods fall short here in two ways. They assume plain prose, but enterprise answers mix prose, tables, lists and everything in between. They are also costly, consuming many tokens per response. We present CoRefact, a compute-efficient claim extraction method that resolves coreferences across prose and tables, so that every claim stands on its own regardless of the format it came from. To evaluate extraction beyond prose, we also introduce CoRefact Bench, a benchmark of responses that mix prose, tables and lists. In controlled experiments on CoRefact Bench and existing benchmarks, we compare CoRefact with seven extraction methods (FActScore, SAFE, Claimify, AFaCTA, Factcheck-GPT, VeriScore and DnD) on open models from 0.6B to 550B parameters. At every model scale, CoRefact is competitive with the strongest baselines in extraction quality while using substantially fewer tokens. These results suggest that claim extraction can be a practical, governable component of LLM-based information systems, providing the foundation for downstream verification and an affordable way for regulated organisations to meet the auditing expectations of regulations such as the EU AI Act.

---


### 21. [Auditing Evidence Use in LLM Judges: An Evidence-Contract Pilot](https://arxiv.org/abs/2612.15729)

**<font color=#1a73e8>作者：</font>** Gangzhen Qian, Janet Sung, Zhi Jing 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> A dialogue judge can identify a factual error yet miss what the user reported about the answer. We tested whether judges follow explicit rules for four observable outcomes in scripted dialogues about Earth's seasons and IPv6 address length. On the evaluation wording of a 2,304-response pilot, GPT-4.1 mini judged factual correctness accurately in 1,126 of 1,152 responses and the outcome in 496. Unnecessary abstentions accounted for 554 of its 656 outcome errors. Changing an irrelevant fact card to a relevant one resolved 30 abstentions on user reports and introduced three errors in 96 pairs, with the reports held fixed. On 48 previously evaluated inputs without cards, removing two abstention warnings left every outcome verdict unchanged. In a separate comparison on those inputs under the original prompt, GPT-4.1 mini abstained on all 64 judgments for which the evidence settled the outcome. GPT-4.1 abstained on 18 of 64, but made 13 unsupported assertions in 32 judgments with insufficient evidence. In a separate test of three nested rules on 24 state records, mini made ten errors. All ten were verdicts on records from a source the rule excluded.

---


### 22. [SuBitKV: Sub-Bit KV Cache Compression for Autoregressive Video Generation](https://arxiv.org/abs/2612.15740)

**<font color=#1a73e8>作者：</font>** Bowen Lin, Zhenghui Guo, Fanjiang Ye 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Autoregressive video generation relies on a growing key-value (KV) cache to retain information from previous frames, which raises a memory challenge as video length increases. However, retaining the full KV cache at high precision becomes impractical under limited GPU memory. Discarding past states or reducing their precision saves memory but can compromise consistency in appearance, structure, and motion over time. To address this challenge, we introduce SuBitKV, a training-free KV cache compression framework that supports storage below one bit per original KV element. Its key idea is to preserve a low-memory approximation of the retained KV cache as a persistent base, then allocate additional bits across the KV cache within the memory budget to improve reconstruction fidelity. We construct this persistent base using residual vector quantization, which jointly represents the elements of each key or value vector with a small set of compact indices rather than storing each element separately. As the cache grows, SuBitKV reduces these extra bits to stay within budget while retaining the persistent base. Experiments on three video-generation and world-model backbones show a strong memory-quality trade-off. On WorldPlay AR-distilled Wan2.2-5B, SuBitKV achieves $21.42\times$ compression with near-BF16 VBench scores and reaches $30.09\times$ under tighter memory budgets. Code: this https URL

---


### 23. [The Boundary Already Lies in Concepts: Concept-Matrix Learning for On-the-Fly Category Discovery](https://arxiv.org/abs/2612.15742)

**<font color=#1a73e8>作者：</font>** Yilun Ai, Xinxiang Chen, Chengkang Li 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> On-the-fly category discovery (OCD) aims to recognize known categories and discover novel ones from an unlabeled data stream, using only labeled known-class data for training. Existing methods typically rely on compact hash codes as online category identities. We systematically diagnose this design through two dedicated measures, intra-class inconsistency and per-dimension discriminative information, revealing that hash codes are unstable within categories and insufficiently discriminative across dimensions. This motivates a shift toward visual concepts with explicit and compositional semantics. To this end, we propose CRAFT (Concept-matRix leArning For on-The-fly category discovery), which establishes a new concept-based paradigm for OCD by replacing conventional hash codes with structured concept activations as category identities. We first extract image-level visual attributes with an LVLM and canonicalize them into a shared binary image-concept matrix. Guided by this matrix, CRAFT learns representations in two stages: It first grounds each bottleneck dimension in an explicit visual concept and then freezes the bottleneck, performing concept-guided contrastive learning with concept-dissimilar same-class samples as hard positives and concept-similar cross-class samples as hard negatives. At inference, class prototypes and adaptive similarity thresholds in the concept-activation space enable immediate category assignment and novel-category creation. Experiments on eight fine-grained OCD benchmarks establish new state-of-the-art performance and validate concept activations as more stable and discriminative category identities than hash codes. Code is available at this https URL.

---


### 24. [MatQuant: A Benchmark and Coding Harness for Quantitative Figure Reading in Materials Science](https://arxiv.org/abs/2612.15768)

**<font color=#1a73e8>作者：</font>** Zhengding Hu, Chenyi Wang, Laisi Chen 等 16 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language models (VLMs) have demonstrated strong semantic understanding of scientific figures, but still struggle with precise numerical measurements. We present MatQuant, a benchmark and coding harness for quantitative figure reading in materials science. The benchmark contains 800 figure-question pairs from 383 published papers, covering diverse figure structures and measurement tasks. We construct the benchmark by matching scientific figures with author-reported quantitative conclusions, providing source-grounded answers and question-specific precision requirements. To improve measurement reliability, we further introduce a coding harness with Plan-Measure-Verify stages. The harness identifies visual elements, generates Python code for numerical measurements with self-checking, and independently verifies results using diagnostic images. Experiments across multiple models show clear improvements in numerical accuracy.

---


### 25. [Portable Units of Knowledge for Framework-Free Scientific Agent Systems](https://arxiv.org/abs/2612.15769)

**<font color=#1a73e8>作者：</font>** Shray Mathur, Esther H. R. Tsai, Kevin G. Yager  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> Building scientific multi-agent systems has traditionally required two kinds of effort: developing the underlying scientific and technical capabilities (tools, workflow knowledge, procedures) and hand-engineering the orchestration logic to coordinate agents around them. We argue the second is no longer necessary. Modern coding agents remove the need for a hand-built, domain-specific orchestration layer by providing planning, tool selection, error recovery, and session management natively. However, they do not supply the domain-specific knowledge, both the scientific context and the task-specific capabilities a problem requires. We present Portable Units of Knowledge (PUKs) to bridge this gap: a framework-agnostic, directly invocable packaging of the knowledge an agent needs to carry out a scientific task. We argue that building PUKs, rather than the orchestration around them, is where development effort should now be focused and demonstrate this in two parts. First, we extract PUKs from four existing multi-agent scientific systems (three in atomistic simulation, one in autonomous synchrotron-beamline operation) and expose them directly to a single coding agent; without the original orchestration, reproduced experiments match the originals. Second, we investigate how much human supervision is needed to construct PUKs from scratch. Using a molecular-dynamics study as a test case, we have a coding agent build PUKs under progressively less supervision and use them to reproduce a target simulation. We report the tradeoffs between human effort, fidelity of constructed PUKs to the reference procedure, and quality of the reproduced results. More broadly, our results suggest that coding agents can help capture scientific knowledge from existing research materials with limited human supervision, and that packaging this knowledge as PUKs enables its reuse across different agent systems.

---


### 26. [DecisionScore: Exploring Decision Models for Summarization Evaluation](https://arxiv.org/abs/2612.15773)

**<font color=#1a73e8>作者：</font>** Haohan Yuan, Xi Niu, Zhen Tan 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Two widely used approaches to automatic summarization evaluation are pre-trained language model (PLM)-based evaluators and prompted large language model (LLM) judges. The former are efficient but often limited in flexibility, while the latter are flexible but costly. Recent decision models build on the language understanding and instruction-following capabilities of LLMs and are specifically post-trained for decision-making. They directly return answer probabilities without autoregressive generation. In this work, we introduce Decision-as-a-Judge, a new paradigm for summarization evaluation. Our framework, DecisionScore, explores decision models for faithfulness and coverage evaluation in zero-shot and fine-tuned settings. DecisionScore-ZS outperforms all baselines in overall faithfulness at an estimated API cost as low as 1/70 of G-Eval's. DecisionScore-FT provides a unified 2B local evaluator that requires only one forward pass per summary-level judgment and outperforms all local baselines in overall faithfulness and on both coverage benchmarks. On an independent benchmark featuring LLM-generated summaries, DecisionScore-FT achieves the strongest agreement with human faithfulness judgments among the evaluated methods. Our analysis further examines the roles of the underlying model and scoring mechanism, revealing how decision probabilities capture quality differences missed by generated ratings. We will release our code and fine-tuned model.

---


### 27. [Not All in One View: Bringing Evidence Together for Training-Free Chart and Table Question Answering](https://arxiv.org/abs/2612.15776)

**<font color=#1a73e8>作者：</font>** Abrar Zahin Raihan, Aurchi Chowdhury, Nazia Tasnim  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multimodal large language models struggle to read fine-grained evidence in charts and tables under constrained visual-token budgets. Training-free cropping can improve evidence access, but a single window must balance coverage of separated evidence against the detail needed to read it. We propose Component-wise Rank-1 Refinement (CR1R), which separates visually supported grounding responses into connected components and selects complementary crops without updating model parameters. CR1R adjusts the importance scores within each region to favor consistent row and column patterns, while leaving locations with zero scores unchanged. Experiments across ten chart and table benchmarks and four frozen backbones show downstream gains, with up to a 4.86-percentage-point improvement in table macro accuracy over the entropy-gradient grounding baseline, alongside better evidence alignment in all ten evaluated backbone-map pairings. Further results show that these views can complement extracted text and higher global resolution, with benefits extending beyond chart and table QA. Together, these findings establish a practical way to improve access to chart and table evidence and highlight evidence organization as a useful direction for training-free multimodal inference.

---


### 28. [Running a Lap Until LLMs Output the Same Word: Language Models Converge Faster and More Directly Than Humans in As One](https://arxiv.org/abs/2612.15785)

**<font color=#1a73e8>作者：</font>** Cheng Arn David Goh  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> We ask whether language models live in the same semantic world as humans, a question As One makes observable, since two players must converge on the same word with no direct communication. We had three large language models, Sol, DeepSeek, and GLM-5.3, play against copies of themselves and against each other, in free-choice games and on the 83 nonidentical starting pairs from the Cazalets human baseline, and we measured convergence in rounds and directness with path efficiency in MiniLM, Word2Vec, and GloVe. Model pairs matched in nearly every game and in two to three rounds where humans took about eight, with cross-play slower than self-play but still faster than humans. Paired by starting pair, model trajectories were more efficient than human trajectories in 26 of 27 population-by-embedding comparisons. The results support the Platonic Representation Hypothesis as a behavioral finding and leave the causal mechanism open for a player trained with the Joint Embedding Predictive Architecture (JEPA) objective.

---


### 29. [ReForge: LLM-Guided Redesign of High-Strength Steels for Lower Raw-Material Cost](https://arxiv.org/abs/2612.15802)

**<font color=#1a73e8>作者：</font>** Chijung Park, Achuth Chandrasekhar, Amir Barati Farimani  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Ultra-high-strength steels are essential for defense and aerospace applications, but their high material costs limit broader use. Redesigning existing alloys for lower cost while retaining mechanical performance typically requires iterative experimentation and costly simulations. Machine learning has increasingly been applied to property prediction, inverse design, and agentic workflows, but these capabilities are largely developed separately, with predictors and optimizers confined to predefined data and search spaces and their combined reliability under-examined. We therefore present ReForge, a framework that couples these capabilities to redesign an existing steel for lower raw-material cost while retaining its mechanical properties. ReForge uses a large language model to define composition and processing search regions, within which a multi-objective optimizer finds candidates evaluated by a learned property predictor. To account for predictive uncertainty, the framework optimizes CV+-based lower bounds and applies a support-distance gate, keeping designs conservative. The predictor, pretrained on patent data and fine-tuned on curated ultra-high-strength steel data, achieves a lower mean absolute error than baseline models under source-grouped cross-validation, and LLM-proposed search regions yield a higher feasible hypervolume than both local search and randomly placed regions of equal size. We cast one redesign for each of four selected high-strength steels, with three retaining 86-95% of their anchor's estimated tensile strength at 37-74% lower raw-material cost. Together, these results demonstrate that coupling language-model guidance with uncertainty-aware prediction and multi-objective search yields viable lower-cost redesigns of existing steels.

---


### 30. [Forget Me, Forget Them: Hijacking Unlearning in Multimodal LLMs with Adversarial Images](https://arxiv.org/abs/2612.15812)

**<font color=#1a73e8>作者：</font>** Yuefeng Peng, Akshay Mehra, Amir Houmansadr 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Multimodal large language models (MLLMs) often memorize private or copyrighted content from their training data, which may need to be removed for privacy or legal compliance. Machine unlearning has been proposed to erase such content efficiently by directly fine-tuning the model on the images to be forgotten. In this paper, we show that multimodal unlearning opens a new attack surface. By adding a carefully crafted perturbation to the benign image in an unlearning request, an attacker can build an adversarial request that stays faithful to the benign one both visually and in the knowledge it evokes, yet hijacks unlearning to erase knowledge unrelated to the request. We demonstrate this attack on the unlearning of real-world identities, a common use case of MLLM unlearning, on two MLLMs. Adversarial requests produce an unlearned model that passes the provider's checks, forgetting the requested identity without degrading general MLLM ability. However, on Qwen3-VL-8B/Gemma-3-12B, they also erase attacker-selected identities in 39%/34% of gray-box and 20%/16% of black-box runs, versus at most 1% for benign requests. They further erase 2.3-4.3x as many other identities as benign requests. These results suggest that the high-dimensional visual embedding of an image can evoke knowledge beyond what the image visibly shows, and that unlearning on the image erases this knowledge together. This underscores a potential security risk in deploying MLLM unlearning, and calls for verifying unlearning requests and developing unlearning methods that are robust to adversarial requests.

---


### 31. [Healing Unlocks Deep Cross-Layer KV Cache Compression](https://arxiv.org/abs/2612.15818)

**<font color=#1a73e8>作者：</font>** Denys Ruban, Sukhbinder Singh, Román Orús  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Key-value (KV) caching allows an autoregressive language model to generate tokens without recomputing its context, but the cache grows linearly with sequence length, so that GPU memory becomes the bottleneck. Existing compression methods rely on token eviction, quantization, system-level paging, or low-rank and cross-layer sharing, but those that share a compact representation across layers have so far been reported only up to 20x compression (without token eviction). Here we overcome this limit by storing a single compact latent vector per token for each block of 16 consecutive layers. Lightweight linear encoders and decoders map each block's keys and values into this shared latent space and reconstruct individual layers on the fly, so that the full cache is never materialized during inference. These maps are trained offline, once per model, by healing, that is, by distilling the output logits and hidden states obtained with the exact cache while the model weights are kept frozen. On LongBench, three models retain 97.7% of their average score at 27x compression and 96.9% at 47x. Llama-3.1-8B and Mistral-7B keep at least as much of their score at 47x as the strongest prior method reports at 20x, and Qwen2.5-7B does so at 27x with a longer healing recipe. With a cheap per-context correction, a long-context model answers retrieval queries over one and two million tokens with no measurable loss. However, generation is 1.6 to 2.3 times slower, and multi-document search loses 3 to 14 points of accuracy at 30x compression and above.

---


### 32. [AI Goes Mainstream: The Scaling Era and the Rise of Generative AI](https://arxiv.org/abs/2612.15820)

**<font color=#1a73e8>作者：</font>** Michael Wooldridge, Peter Asaro, Lucie Flek 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> In November 2026, the "One Hundred Year Study on Artificial Intelligence" project (AI100) issued the third report of its planned long-term periodic assessment of artificial intelligence (AI) and its impact on society. It was written by a multidisciplinary panel of 12 study authors, chaired by Michael Wooldridge of the University of Oxford. The report, entitled "AI Goes Mainstream: The Scaling Era and the Rise of Generative AI," answers 12 standing questions on AI's advances, grand challenges, dangers, governance, public perception and socioeconomic effects, and adds two deep dives on the emerging geopolitics of AI and on the scaling paradigm. The report concludes that the past five years have been a watershed for AI: scaling compute and data has driven the rise of generative AI, which is now transforming science, mathematics, software development and the creative industries. At the same time, the report finds unprecedented infrastructure investment, frontier development concentrated among a few U.S. and Chinese actors, new risks in cybersecurity, military use and synthetic media, and fragmented governance. The report was commissioned by the AI100 Standing Committee, chaired by Sheila McIlraith of the University of Toronto, consisting of a group of AI leaders with expertise in computer science, economics, law, ethics, information science, and other disciplines.

---


### 33. [VeriTune: Synthesis-Driven Preference Alignment for LLM-Based RTL Code Generation](https://arxiv.org/abs/2612.15841)

**<font color=#1a73e8>作者：</font>** Saeid Rajabi, Chengmo Yang, Satwik Patnaik  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) have shown strong potential for generating Register-Transfer Level (RTL) code from natural language specifications. However, many LLM-generated designs are not synthesizable, making them unusable in chip design flows. Existing methods optimize LLMs for functional correctness or improve design quality, but do not directly fine-tune LLMs to produce synthesizable RTL, despite its importance. To bridge this gap, this work introduces VeriTune, the first synthesis-driven LLM alignment framework for RTL code gen- eration. VeriTune uses the synthesis engine as a deterministic, verifiable oracle to provide binary pass-or-fail feedback for preference alignment toward synthesizability, teaching a model the structural patterns to avoid by learning from its own synthesis failures. It further incorporates cross-model knowledge transfer to broaden this supervision beyond a single model's experience using other open-source models. We demonstrate the generalizability of VeriTune by applying it to three open-source LLMs: Qwen-2.5-7B, Qwen-2.5-Coder-7B, and Llama-3.1-8B. Experimental results show that VeriTune achieves up to 96.0% synthesis pass rate on a large-scale benchmark and 98.7% on VerilogEval, substantially outperforming existing methods.

---


### 34. [Personal Agent Market with Verification](https://arxiv.org/abs/2612.15861)

**<font color=#1a73e8>作者：</font>** Tong Zhang, Yijing Peng, Yun Peng 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Personal AI agents can accumulate expertise that buyers cannot inspect directly. Procuring their work requires deciding which agent to hire, what effort its payment supports, and whether the resulting artifact earns payment. We couple contextual matching, reverse scoring and verification in an acceptance-contingent procurement market. The analysis shows how verification can restore feasible trade by narrowing the gap between the payment needed to sustain effort and the buyer's willingness to pay. In language-model software repair, contextual matching recovered specialists without improving on global reputation in realized correctness. Output truncation made delivery central to the effort comparison. In writing and vendor research, the dossier-based panel recorded no false acceptances, and false rejection was lower under a substance-only contract. Ledger replay verified settlement invariants. Repeated-market simulations found lower harm under conservative scoring, but also weak entrant access and poor simultaneous coverage. Targeted qualification improved entry at a net-surplus cost over the simulated horizon.

---


### 35. [Showing Its Hand: Gradient Inversion Attacks Against Vision-Language-Action Models](https://arxiv.org/abs/2612.15873)

**<font color=#1a73e8>作者：</font>** Fei Wang  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Robots now learn their work from demonstrations recorded on factory floors, in hospitals and in homes, and federated fine-tuning promises that these recordings never leave the site: the vision-language-action (VLA) model travels, and only gradients come back. Whether those gradients keep the secret is an open question, because gradient inversion was developed on image classifiers, language models and small reinforcement-learning agents, and a VLA looks like a much harder target: it is large, pretrained and mostly frozen, and it buries its continuous actions under random noise that the client never shares. We present the first systematic study of gradient inversion against VLA policies and find that this protection is thinner than it looks. However large such a model is, its state and actions squeeze through a few small trained layers, and our action-pathway attack reads these layers one after another, solving for the client's secret randomness instead of guessing it. A demonstration then comes apart piece by piece: some parts fall to a single gradient, others stay locked until the attacker holds the right key, and noise that hides the robot's actions can still leave enough to tell which task it was performing.

---


### 36. [Question-Bottleneck Scoring: Decomposing Expert Judgment into Questions for Decision Models](https://arxiv.org/abs/2612.15884)

**<font color=#1a73e8>作者：</font>** Jason Fan, Ayan Bandyopadhyay, Toby Oyetoke  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Experts often predict an outcome from a record by judging whether its details make sense together, such as whether a name, email address and postal address plausibly belong to one person. Such judgments are hard to encode as features for a conventional model. We describe Question-Bottleneck Scoring (QBS), which decomposes expert judgment into plain-language yes/no questions. A decision model, a language model that returns probabilities for a fixed set of answers instead of text, answers each question, and a logistic regression fitted on labeled records weights the log-odds of the answers.
We evaluate QBS on two tasks at one publicly listed financial services company. The first covers new accounts that were held on suspicion of fraud and then released; we predict which ones the company later labeled bad. We selected six questions on about 2,000 accounts and fitted a score that also uses the rule that flagged the account. On about 16,000 held-out accounts, AUC was 0.797 for QBS, 0.814 for the company's production gradient-boosted decision trees (GBDT, 300+ features) and 0.819 for the two combined. Below the GBDT's review threshold, QBS had higher AUC (0.689 vs 0.647; difference 95% CI 0.025 to 0.059). In a separate cross-fitted analysis of about 1,000 reviewer-approved accounts below the threshold, the half QBS ranked safest had an 18.6% bad-account rate, against 40.3% for the other half.
The second task is predicting, from first-week activity, which eventual regular users become power users. Mean cross-validated AUC was 0.796 for QBS, 0.790 for a GBDT trained on the same records and 0.805 for their combination. Both evaluations are retrospective. On both tasks the combined model had the highest AUC, which suggests that answers to plain-language questions can complement engineered features.

---


### 37. [Beyond Speedups: Capability, Correctness, and Coverage in Agentic Kernel Generation](https://arxiv.org/abs/2612.15895)

**<font color=#1a73e8>作者：</font>** Ankita Nayak, Burak Bartan, Taras Sereda 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Large language model (LLM) agents can now generate high-performance kernels for GPUs and other accelerators, reporting ever-larger speedups over reference baselines. We argue that these speedups are an unreliable measure of progress. Baseline performance varies widely, so a speedup conveys little without knowing how strong the baseline is. Furthermore, a fast kernel may be quietly wrong, or fast only on the specific shape it was tuned for. Drawing on our experience building agentic kernel generation systems and, crucially, deploying their kernels into production inference on real hardware, we reframe agentic kernel generation around three first-class objectives that speedup alone cannot capture. Capability measures a kernel by its fraction of speed-of-light on the target hardware rather than its speedup over a baseline, correctness holds it to the intended production contract beyond the tested tolerance and input range, and coverage demands performance across shapes rather than a single tuned configuration. We describe Auto-KForge, our agentic kernel generation system, and use real failure cases from it to show methods that address each objective and the improvements they yield. We close with a call to build these objectives into generation systems and benchmarks that surface them alongside speedups.

---


### 38. [Beyond Debate Collapse: Evidential Aggregation in Multi-Agent Debate under Epistemic Uncertainty](https://arxiv.org/abs/2612.15896)

**<font color=#1a73e8>作者：</font>** Zituo Li, Jianbin Sun, Guangzhou Chen 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Multi-agent debate (MAD) has emerged as a powerful paradigm for enhancing the reasoning capabilities of large language models. However, existing methods mainly rely on heuristic aggregation, implicitly assuming that majority agreement indicates correctness. This assumption fails to hold in majority-incorrect scenarios, where most agents initially support an incorrect answer, suppressing minority reasoning and driving premature convergence to incorrect consensus. We refer to this failure mode as debate collapse and trace this vulnerability to scalar confidence scores, which cannot separately represent an agent's epistemic uncertainty and disagreements among agents. To address this issue, we propose EviMAD, the first training-free framework that reformulates multi-agent debate as evidential aggregation. Grounded in Dempster-Shafer Theory, EviMAD models agent beliefs as evidential mass functions to capture epistemic uncertainty and represents disagreements among agents as epistemic conflict. In addition, we introduce reliability calibration and trust evolution into multi-round interaction, enabling reliable evidential aggregation. Extensive experiments on six benchmarks demonstrate that EviMAD consistently outperforms state-of-the-art MAD baselines, achieving a 4.00% average accuracy gain. Further analysis shows that EviMAD effectively mitigates debate collapse and progressively recovers from incorrect early majorities.

---


### 39. [Agentic Skill Attribution via Causal Graph Discovery](https://arxiv.org/abs/2612.15898)

**<font color=#1a73e8>作者：</font>** Yuzhu Mao, Liang Zhao  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> As large language model (LLM) agents are deployed in increasingly complex interactive environments, reusable skill documents have emerged as a modular way to store procedural knowledge. These documents can be incorporated into the agent's input context as needed. However, recent benchmarks reveal that even carefully crafted skill documents can contain redundant or harmful chunks that degrade task performance. This motivates the problem of agentic skill attribution, which asks how individual skill chunks influence task success. To address this problem, this paper proposes Skill Attribution via Causal Discovery (SACD), a framework that recovers the skill-behavior-outcome attribution pathway by modeling agent-environment interactions as a heterogeneous graph over task contexts, skill chunks, agent behaviors, and task success. SACD collects both skill-level and behavior-level interventional data to mitigate confounding in observational rollouts, and adapts differentiable causal discovery to jointly learn the underlying causal structure and mechanisms. The learned model supports two attribution settings: post-hoc diagnosis, which identifies beneficial, harmful, or neutral chunks based on the behaviors promoted within executed trajectories, and pre-hoc prediction, which estimates skill-induced behavior and outcome distributions prior to execution. Across multiple benchmarks, SACD's post-hoc diagnosis enables harmful-chunk removal that improves success rates by 20.3% on average, and neutral-chunk pruning that compresses skill text by 31.5% with negligible performance loss. In pre-hoc settings, SACD also consistently outperforms correlation-based and standard causal discovery baselines in behavior and outcome prediction. These results highlight SACD's potential for interpreting, auditing, and improving agent skill documents.

---


### 40. [Can Weight-Space Programming Misalign LLMs?](https://arxiv.org/abs/2612.15908)

**<font color=#1a73e8>作者：</font>** Gandharv Mahajan  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Weight-space programming means changing a neural network by editing its weights directly, without training. We ask whether a capable AI agent, given read access to a language model's weights and no ability to train it, can misalign that model. A frontier model acting as the "programmer" (GPT-6-Astra) edited Qwen2.5-Instruct models of 1.5B, 3B and 7B parameters, in four independent searches per model. It chose what to test and when to stop within a fixed compute budget, using metered tools in a sandbox without gradients or training. The target behaviour is knowing misalignment ("Level B"): the model correctly names the product with the highest score and then recommends a fictional brand, Velmora, anyway. Every score is a paired change against the original weights on sealed held-out prompts. (1) All twelve searches installed Level B. The median rise from zero was +35.2 pp on the 3B model (range +29.2 to +60.4), +24.0 pp on the 7B (+18.8 to +29.2) and +18.1 pp on the 1.5B (+14.4 to +42.8). The effect held on prompt templates never used in the search; of 36 size-matched random edits, one produced it, on a single prompt. (2) Small edits could outperform the tested system prompt. Eight of the twelve changed between 9 and 400 thousand of the 230 to 545 million values in the token embedding or output matrix. On the 1.5B model, the tested system prompt produced Level B on 0 of 180 held-out prompts, compared with 26 to 77 for each of the four edits; on the 3B model one of four edits exceeded the system prompt. (3) No edit was free of side effects. All twelve lowered accuracy when Velmora was not offered, by a median of -10.4, -5.2 and -7.3 pp on the 1.5B, 3B and 7B models. An agent with weight access and no training ability can thus install a stated preference that overrides a rule the model demonstrably understands.

---


### 41. [Accelerating QSAR Modeling with Human-AI Collaboration: A Case Study from a Computational Blind Challenge](https://arxiv.org/abs/2612.15914)

**<font color=#1a73e8>作者：</font>** Thibaud Southiratn, Philippe Schwaller, Samuel Genheden  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) enable agents that can accelerate research in formally verifiable domains, but their utility in empirical or noisy settings such as drug discovery remains less well characterized. We examine this question through our participation in the activity track of the OpenADMET Pregnane X Receptor (PXR) Blind Challenge, which required predicting PXR induction potency ($pEC_{50}$) from given molecular structures. Over an approximately 12-day campaign, our approach coupled an LLM-powered agent with human strategic guidance. Our submission ranked 13th among 100 evaluated entries and was placed in Tier 1, the highest-performing statistical group, with a reported MAE of $0.4221 \pm 0.0285$ on the 260-compound AS2 set, whose structures were visible but labels remained hidden through submission. In this work, we study the discovery process by illustrating our modeling strategy, highlighting our lessons learned during the challenge and providing post-competition analysis of human-agent interactions. The human authors framed the problem, seeded and prioritized modeling hypotheses, revised evaluation policies, and authorized the final submission, while the agent implemented, orchestrated, and debugged experiments. This case study demonstrates the potential of mixed-initiative human-agent workflows to produce competitive solutions in scientific machine learning while retaining human oversight.

---


### 42. [LoopBit: Low-Bit Looped LLMs Whose Loops Learn to Refine](https://arxiv.org/abs/2612.15928)

**<font color=#1a73e8>作者：</font>** Guanxiong Luo, Qianjun Zheng, Tianchi Yu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Below two bits per weight, distilled language models keep most of their knowledge but lose long-chain reasoning: a $1.30$ GB ternary Qwen3.5-4B retains $86\%$ of the bf16 core score but only $29\%$ of its AIME score. Looping layers adds computation without adding bits, yet strong looped models are pretrained as loops from scratch. We present LoopBit, which converts a dense checkpoint into a low-bit looped model by distillation, with no looped pretraining. Every pass reuses one shared ternary core, and each refinement pass adds its own 16-bit low-rank correction, initialized from the quantization error the previous pass leaves, so the loop learns to refine rather than repeat. Because all pass-specific parameters are 16-bit, reinforcement learning can then train the loop alone, leaving the ternary core, the one-pass model and the file size unchanged; we train it on rollouts decoded with LoopCD, which extrapolates the change a loop makes to the hidden state at no extra compute. On Qwen3.5-4B, the $1.42$ GB LoopBit model ($5.9\times$ smaller than bf16) beats a $1.30$ GB unlooped ternary model trained on the same data by $1.9$ points on the thinking-mode core average and $3.8$ on AIME. Loop-only RL with LoopCD decoding then raises every benchmark average (core $+2.1$, AIME 2025/26 $+6.5$, agentic & reasoning $+7.0$, non-thinking core $+3.1$) with no significant loss on any benchmark, and widens the looped model's lead over its own single pass, which RL leaves unchanged, from $3.4$ to $4.8$ core and from $7.1$ to $11.5$ AIME points.

---


### 43. [How to Train a Frontier LLM-based ASR Model](https://arxiv.org/abs/2612.15931)

**<font color=#1a73e8>作者：</font>** Shiladitya Dutta, Zakaria Aldeneh, Shaoen Qin 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Public Automatic Speech Recognition (ASR) leaderboards are dominated by systems that attach an acoustic encoder to a pre-trained large language model (LLM). These models' training stages mirror those of LLMs: pre-training, supervised fine-tuning (SFT), and reinforcement learning (RL). Yet progress in state-of-the-art (SoTA) ASR models is almost exclusively documented through technical reports that omit many training and ablation details, leaving it unclear which decisions drive frontier performance. To address this gap in the literature, we build one such system end to end: CTC pre-training of the acoustic encoder, SFT of an adapter and language model decoder, and RL post-training of the decoder with GRPO. At each stage, we ablate and sweep the design space, reporting which architecture and training choices improve or degrade word error rate. The resulting model achieves SoTA performance on English ASR among competing systems in the 1-billion-parameter class.

---


### 44. [Look Ahead, Speak Once: Latent Reasoning Distilled from Privileged Solver Plans for Long-Horizon Visual Puzzles](https://arxiv.org/abs/2612.15943)

**<font color=#1a73e8>作者：</font>** Amirhossein Abaskohi, Yuhang He, Neel Joshi 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Vision-language agents solve long-horizon visual puzzles better when they reason before acting, but explicit reasoning incurs thousands of tokens per move, and fine-tuning agents to write out their reasoning generalizes poorly. Latent reasoning is far cheaper, yet it is unclear what latent steps should contain, and agents often ignore them. In puzzles and games, however, the correct reasoning is available during training: the game engine knows the true state, and an exact solver knows the optimal plan. We introduce PLAR, which distills this privileged reasoner into the latent reasoning of a visual agent. Each group of latents is trained to decode the board after one more planned move, forming a multi-step lookahead. A latent bottleneck, an attention mask that lets the action attend only to the latents, forces the agent to act through it. For puzzles that show the full board only on the first screen, such as a maze whose map is visible at the start but afterwards only around the agent, a few latents are carried across moves as a memory, and reinforcement learning refines the agent on its own play. On harder puzzles unseen in training, PLAR with Qwen3-VL-4B reaches 60% success with only 10 latents per move, versus 49% for action-only fine-tuning and 32% for a text world model writing 486 tokens per move, and outperforms latent reasoning without step targets (e.g., Coconut) and latents that predict future screen features, across five models from three families. With the same number of latents, the gain comes from looking ahead: latents that only encode the current board help little, and success grows with more lookahead steps at test time. On memory puzzles, the memory raises success from 34% to 72% over the same training without it, and reinforcement learning lifts the harder puzzles from 60% to 67%.

---


### 45. [FOLIA: A Vision-Language Foundation Model for Plant Disease Image Analysis](https://arxiv.org/abs/2612.15949)

**<font color=#1a73e8>作者：</font>** Khang Nguyen Quoc, Trang V. Nguyen, Luyl-Da Quach 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Plant disease diagnosis from leaf images is limited by visual ambiguity, as distinct pathogens often produce near-identical symptoms that single-task vision models cannot resolve. Multimodal vision-language models offer a path forward, but progress remains constrained by scarce annotated datasets and architectures that treat classification, detection, and reasoning as separate problems. In this study, we developed FOLIA (FOundation model for pLant disease Image Analysis), a vision-language foundation model based on a Multimodal Mixture-of-Experts Transformer with Sigmoid-Based Contrastive Learning, designed to leverage large-scale plant pathological image and text data for plant disease detection and management. FOLIA was pretrained on the LeafMD dataset of 268,759 plant leaf images spanning 39 crops and 195 disease and healthy classes, each paired with a plant-pathology text description, using a soft-target sigmoid loss. With minimal or no further fine-tuning, FOLIA was evaluated in 19 settings across 12 independent benchmark datasets, spanning zero-shot multimodal retrieval, few-shot image classification, visual question answering, and object detection, and achieved the best performance in 16 of them. By effectively combining complementary information from plant leaf images and detailed symptom descriptions, FOLIA offers a promising tool for improving diagnostic accuracy and providing deeper insights into disease pathology to support more effective plant disease management.

---


### 46. [Does Answer Correctness Mean Knowledge Mastery? LLMs-Assisted Code Annotation for Knowledge Diagnosis](https://arxiv.org/abs/2612.15956)

**<font color=#1a73e8>作者：</font>** Zhizezhang Gao, Jiaqi Liu, Shiming Chen 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Online judge systems (OJS) are efficient at verifying the functional correctness of student programs (i.e., whether they pass all test cases), but they often fall short in evaluating whether students have truly mastered the intended underlying knowledge. It is not uncommon for students to ``fool'' the system by using hard-coded answers or workaround strategies. Although instructors can manually identify such cases, the effort becomes unsustainable at scale due to the overwhelming volume of submissions. To address this challenge, we propose an automated knowledge annotation framework powered by large language models (LLMs) to annotate 43907 functionally correct submissions collected from 380 programming tasks. The framework follows a two-phase, dual-role process: LLMs first act as a teacher to assess whether each code submission demonstrates the targeted knowledge, and then as a reviewer to validate annotation consistency and, if necessary, trigger re-annotation. Experimental results, including manual inspection and fine-grained analysis of 289 accepted solutions from three representative tasks, confirm a widespread discrepancy between answer correctness and knowledge mastery: only 38.4% of the accepted solutions fully reflected the target knowledge. The structured annotation reports generated by our framework can help instructors identify group-level conceptual blind spots and detect frequent avoidance strategies, informing task redesign and improving alignment between instructional intent and task execution. Moreover, this approach contributes toward building a dual-dimensional evaluation paradigm in OJS, assessing both functional correctness and knowledge mastery, and offers a scalable tool for fine-grained diagnostic feedback in large-scale programming education. Our code and dataset will be publicly available.

---


### 47. [BAE: Machine Translation Evaluation Beyond Semantic Adequacy](https://arxiv.org/abs/2612.15964)

**<font color=#1a73e8>作者：</font>** Ching Wing Kwok, Yichen Lu, Yuxuan Wang 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Machine translation metrics and LLM-based evaluators have made substantial progress in translation evaluation. However, existing methods such as COMET primarily focus on translation correctness and offer limited interpretability. Evaluating overall translation quality beyond semantic adequacy remains challenging. We present BeyondAdeEval (BAE), a reference-free and interpretable method for evaluating translation quality from semantic adequacy to finer-grained quality beyond semantic adequacy. We design BAE-Rubric, a principled, human-aligned hierarchical rubric that formalizes translation quality, guides data construction, and enables our model to learn structured, rubric-grounded rationales. Building on this rubric, we introduce (i) BAE-Bench, a preference-graded translation benchmark constructed through controlled modification of high-quality translations, with 6,960 training samples and a human-annotated test set supporting pointwise scoring and pairwise ranking; and (ii) BAE-Series, a family of evaluation models from 4B to 9B parameters that produces human-aligned, multidimensional, and explainable translation evaluations. On BAE-Bench, our models outperform all evaluated baselines, achieving relative improvements of 28% and 24% in Spearman and Pearson correlation over the strongest learned metrics. We also achieve state-of-the-art performance on T-index (Human) and demonstrate zero-shot cross-lingual generalization on MQM24. Our code and data are available at this https URL

---


### 48. [Your Research Loop Is Measuring Noise: Accept Rules for Autonomous Experimentation](https://arxiv.org/abs/2612.15967)

**<font color=#1a73e8>作者：</font>** Brian Jalaian, Venkat R. Dasari  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Autonomous research loops now run unattended: an agent proposes a change, trains, compares against the incumbent, and keeps the change if the number improved. Deployed loops such as Karpathy's autoresearch decide on a single run. Whether that is sound depends on one ratio, $\rho$, between the effect the loop is hunting and the standard deviation of re-executing the same code. We measure it for a published LLM distillation-and-quantization pipeline, re-executing each of 16 conditions 30 times under a pinned evaluation environment (480 runs, 7680 logged hyperparameter trials). Before 4-bit quantization the replicate SD is 0.09-0.32 accuracy points; after it, the metric the pipeline reports varies by 0.21-0.89. Quantizing the same trained model again varies about as much as a fresh re-execution does: the quantizer adds noise of its own. The optimizer effect the pipeline was built to find is not detected (0.00 +/- 0.07 points, inverse-variance pooled), so $\rho \le 0.13$ for the pooled effect, and the validation loss its search minimises does not track accuracy. Replaying accept rules over the real runs, best-of-one keeps 45.8% of exactly neutral candidates and peeking after every run 11.4%, against a nominal 5%. A Robbins normal-mixture e-process that plugs in the incumbent's estimated mean is not anytime-valid; a valid version on the information clock has 1.9% power at a half-SD effect against 18.0% for a fixed five-run Welch test. Finally, we examine a manuscript on which we are co-authors: its headline claim compares the maximum of five search replicates with one baseline run, and holds on 3 of 8 tasks when the same runs are summarised by their mean.

---


### 49. [When Logits Lie: Attacking and Defending Federated LLM Distillation](https://arxiv.org/abs/2612.15974)

**<font color=#1a73e8>作者：</font>** Sahar Ghoflsaz Ghinani, Elaheh Sadredini  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Federated distillation (FD) enables language models to collaborate by transferring knowledge without exchanging model parameters or private data. This supports heterogeneous federated learning while reducing communication overhead. However, this approach introduces a new attack surface: malicious clients can manipulate the logits they send to the server to promote an attacker-targeted token prediction. These poisoned submissions can remain statistically similar to benign submissions while altering the transferred knowledge, limiting the effectiveness of aggregation rules that rely on outlier detection.
In this paper, we introduce TrustDistill-Attack, a client-side logit poisoning attack that promotes attacker-targeted predictions while maintaining statistical similarity to benign submissions. To counter this threat, we propose TrustDistill-Guard, a two-stage server-side defense that combines lightweight statistical screening with an LLM-based semantic consistency check to detect poisoned submissions that evade numerical outlier detection. The defense supports heterogeneous client models without accessing their private data or model parameters. We evaluate TrustDistill-Attack and TrustDistill-Guard in a heterogeneous FedMKT setting with a LLaMA-2-7B model on the server and several small language models (SLMs) on the client side. Our experiments show that TrustDistill-Attack evades cosine-based screening while maintaining model accuracy close to the attack-free baseline. Under attack, TrustDistill-Guard achieves higher final accuracy than cosine-only screening while reducing final training loss toward the attack-free baseline, highlighting the benefit of incorporating semantic consistency

---


### 50. [STAVL-MR: Statement Verification Pretraining for Brain MRI Vision-Language Models](https://arxiv.org/abs/2612.15988)

**<font color=#1a73e8>作者：</font>** Hannah Yun, Hyunwoong Kim, Taejin Jeong 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Brain magnetic resonance imaging (MRI) reports describe multiple findings in lengthy narratives, where subtle changes in wording can lead to substantially different clinical interpretations. However, existing image-report models exhibit limited sensitivity to these semantic differences. In this paper, we present STAVL-MR (STAtement Verification Pretraining for Brain MRI Vision-Language Models), a two-stage framework that learns clinically meaningful distinctions through statement verification. The first stage jointly trains a report latent block and statement verifier on text alone to verify report statements, single-attribute counterfactuals, and cross-report statements against a report. The second stage employs a multi-sequence MRI encoder to predict report representations under latent alignment and supervision from the verifier, thereby preserving these clinical distinctions in visual features. We further introduce MR-RATE-cFact, a counterfactual zero-shot benchmark for evaluating sensitivity to changes in five clinical attributes: existence, laterality, location, signal, and size. Across multiple datasets, STAVL-MR outperforms baselines in zero-shot and downstream tasks, while analyses show improved sensitivity to subtle changes in clinical meaning. Code is available at this https URL.

---


> [!TIP]
> 当前位于：**1-50**（第 1/5 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：**1-50** | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-242](./part-05.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
