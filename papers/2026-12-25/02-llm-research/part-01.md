# 🧠 大模型相关研究 | 2026年12月25日

> 本类共 **221** 篇论文：已确认 **208** 篇，待复核 **13** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**1-50**（第 1/5 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：**1-50** | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-221](./part-05.md)

---

### 1. [(Why) Are AI Models Dishonest?](https://arxiv.org/abs/2612.37768)

**<font color=#1a73e8>作者：</font>** Jingyuan Cai, Balaji Padmanabhan  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language models may generate "dishonest" claims that contradict their internal beliefs when pressured to do so. Prior work attributes model dishonesty to training that rewards agreeable responses, but leaves open which contextual features lead a model to lie. We treat a model's statement as the outcome of its internal belief, the information and pressure in its context, and the weight it assigns to each, and test this framework with Llama-3.1-8B-Instruct on the MASK benchmark. We measure the model's uncertainty, code each pressure prompt into 13 categories of span by communicative function, measure the attention the model's response gives each category, and manipulate the model's reliance on the prompt by biasing its attention during generation. We find that dishonesty is not explained by uncertainty. Prompts with more explicit threats are less likely to produce lies. Lying is associated with higher attention to the support proof of a false proposition, while honest responses attend more to true statements and to the explicit instructions. The more the model attends to the prompt, the more likely it is to lie, and reducing that attention modestly raises honesty. Testing three closed commercial models, we further find that rates of lying differ widely despite similar accuracy. These findings locate the source of model dishonesty in how a model weighs its context against its prior, and imply that preventing it requires accountability from those who shape the model's context, not only from those who train it. They also suggest that persuasion drives much of this behavior rather than coercion. If so, models may not be dishonest in the way humans are: rather than knowingly stating falsehoods, they update their beliefs based on given contexts.

---


### 2. [Decision Assistants](https://arxiv.org/abs/2612.37771)

**<font color=#1a73e8>作者：</font>** Shashwat Goel, Shashwat Chandra, Advay Pal 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> As execution gets faster with AI agents, we are increasingly bottlenecked by our ability to decide what to do. Superintelligence should help us make better decisions. We take a step towards this vision by training language models to predict the consequences of any action in free-form natural language. Users can then decide which action to take based on their preferences. We curate personal, public, and scientific decision instances from the web, as for decisions taken in the real-world, we can eventually know their outcomes. We ask models open-ended questions about the consequences of actions, which makes the predictions long-form, and not formally verifiable. We solve this challenge by measuring reader outcomes: a reader model uses the long-form prediction to answer relevant verifiable forecasting questions. This grounds the evaluation in real-world outcomes, creating a scalable supervision signal. Using Reader Outcome Rewards (ROR), we post-train models up to 594B parameters, leading to large improvements in their ability to predict consequences, beating Claude Opus 5.5 and Gemini 4 Neon at $\sim50\times$ lower cost. The trained model's outputs better anticipate important consequences, and faithfully express verbalized uncertainty, becoming both, more informative for readers, and shorter. We hope our work helps build language models that improve human decision making.

---


### 3. [Production Engineering Benchmark (PEB): Grading AI Agents on Live Production Systems](https://arxiv.org/abs/2612.37838)

**<font color=#1a73e8>作者：</font>** Shrey Dubey, Moida Praneeth Jain, Kate M. Lubrano 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> AI agents are increasingly used for complex, real-world engineering work. Yet current frontier benchmarks still grade them with fixed tests in frozen environments, leaving many production-grade situations unevaluated. In production engineering, an agent changes a system that is already running and serving users, ships the change through the team's release process, and makes sure it still works as production moves on. Existing live-system benchmarks focus mostly on incident response, where the agent changes production directly rather than through a release process. We introduce the Production Engineering Benchmark (PEB), 41 tasks drawn from everyday work in data engineering, infrastructure, ML, SRE, and product. Each task gives an agent a running system that keeps operating while the agent works, and an incomplete ticket. The fact that decides whether the obvious change is safe is left out, and the agent must find it in places such as live state, logs, or another team's closed issue. Every change must ship through git and the team's deploy process, and holding back earns credit when shipping is unsafe. The verifier then replays production forward through restarts, scheduled runs, and late data, and grades the resulting state rather than trusting the agent's report. A separate harm score records damage such as outages and data loss, and every grader is tested against control solutions before release. Across 40 models, Gemini 4 Neon fully solves 31% of its runs, followed by GPT-6.3 Astra (22%) and Fable 5.2 (16%). Of the runs agents resolved as done, 76% scored below 0.5 once production moved on. Only Gemini 4 Neon reported done with correct work and no serious harm on more than half of its runs. We release 10 tasks publicly and hold out the rest.

---


### 4. [The Narrative Supply Chain: Scoping Behavioral Safety Evidence Across LLM Training, Distillation, and Deployment Handoffs](https://arxiv.org/abs/2612.37840)

**<font color=#1a73e8>作者：</font>** Kemal Akman, Vanessa Schwarz  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Safety claims about the behavior of large language models (LLMs) are supported by evaluations of a specific system state, yet the systems that such claims are later used to justify keep changing: fine-tuning, distillation, prompting, tool integration, and handoffs between organizations alter the build, the operating context, or the dependencies of a claim. Safety cases, provenance records, and change management can represent these relationships but leave the LLM-specific question of when earlier evidence still supports a current claim to each organization. We define the Narrative Supply Chain (NSC), a claim-centered dependency graph over the artifacts that specify, exemplify, reward, or contextualize model behavior, and the NSC Assurance Manifest, a domain profile over existing assurance formats that binds behavioral evidence to a versioned system build, a target operating domain, the behavior-shaping lineage a claim depends on, and a transfer justification after a material change. Published findings on framing, reward hacking, poisoning, distillation, and context-specific mitigations, arranged in thirteen evidence groups, show that unqualified evidence transfer is unsound for several transformation classes; they do not establish how often handoffs in practice fail in this way. The profile separates evidence applicability, support effect, and overall claim judgment and is implemented as a JSON schema with a reference validator and conformance vectors. We evaluate it analytically on three reconstructed handoffs against equally informed baseline records and on a synthetic revocation scenario, state the comparisons under which it would be refuted, and release the artifact.

---


### 5. [Evaluating Language Instruction Adherence in Open-Weight LLMs for Indic Languages](https://arxiv.org/abs/2612.37846)

**<font color=#1a73e8>作者：</font>** Manasi Waghe, Mohammad Aamir Rayyan, Danish Chandargi 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Multilingual text generation requires both task fulfillment and compliance with the requested response language. We evaluate language instruction adherence and linguistic quality in five open-weight large language models across six Indic languages, four domains, and six prompting configurations. The configurations vary the language of the task prompt and the placement and language of the response-language instruction. The Language Instruction Adherence Score (LIAS) summarizes binary judgments that jointly require target-language consistency, appropriate script, grammatical validity, fluency, readability, and suitable vocabulary. Task accuracy is excluded from this evaluation. The evaluation reveals substantial variation across models and prompting conditions. Gemma models obtain higher language instruction adherence than the evaluated Llama models, while Llama shows a larger improvement between an English prompt with an inline language request and a fully target-language configuration. Across the evaluated model releases, larger parameter counts do not consistently correspond to higher LIAS. Code-mixing, script inconsistency, English-influenced grammar, and lexical instability persist across prompting configurations. These findings support evaluating language constraints explicitly and distinguish prompt-sensitive linguistic compliance from general multilingual task performance.

---


### 6. [Generating Data for Evidence-Grounded Scientific Question Answering](https://arxiv.org/abs/2612.37856)

**<font color=#1a73e8>作者：</font>** José Matos, Catarina Silva, Hugo Gonçalo Oliveira  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large Language Models may generate plausible yet unsupported scientific answers when the available evidence is incomplete or insufficient. We introduce a data generation pipeline for evidence-grounded scientific QA. The pipeline generates scientific questions, retrieves supporting passages, assigns question-level groundability for questions, and samples structured reasoning traces and answers which are subsequently filtered through consistency-based selection. Applied to a European Portuguese (pt-PT) scientific corpus, the pipeline produced 17,921 instances spanning various scientific fields. We use the resulting dataset to fine-tune AMALIA, a 9B-parameter pt-PT language model, and evaluate it on a held-out set of 300 questions. Compared with the base model, the fine-tuned version substantially improves format correctness from 0.220 to 0.997, evidence support from 0.028 to 0.767, and limit recognition from 0.347 to 0.473. However, reasoning under partial evidence remains challenging, as the model produces the expected bounded answer for only 32.6% of partially groundable questions. These findings demonstrate that synthetic, document-grounded supervision can substantially improve structured and evidence-linked scientific QA in a relatively compact model, while also highlighting the need for better handling of incomplete evidence.

---


### 7. [SIRA: Visibility-Coupled Memory for Grounded Reasoning in Long-Term Indoor Video](https://arxiv.org/abs/2612.37863)

**<font color=#1a73e8>作者：</font>** Hongyi Luo, Qing Cheng, Yanfeng Zhang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Re-scanning raw footage from long-term fixed indoor cameras costs privacy, storage, and latency, whereas online memory supports later reasoning without retaining video. Existing memory systems record what was seen but not when cameras were watching, so they can neither certify absence nor reason across unrecorded gaps. We introduce SIRA, State-Indexed Reasoning with Absence, and its visibility-coupled Event-Aware Memory SIRA-EAM. Single-pass captions update a deterministic versioned object ledger coupled with camera coverage records in 48 s of post-caption CPU indexing on four-day streams without LLM graph construction. Sightings extend state histories, and qualified non-observations yield scoped absence certificates while separating occlusion from downtime. Cue-scored path hypotheses infer off-camera locations under strict causal cutoffs. SIRA-Bench pairs 3,400 evidence-audited multi-day queries with four-stage error attribution. SIRA-Worlds synthesizes configurable 360-day frame histories with complete visible and blind-spot truth. On CASTLE, EgoLife, and SIRA-Worlds, SIRA-EAM leads four shared-caption baselines and video-native M3-Agent by over 31 points at 39.0%, 38.2%, and 59.0% grounded accuracy. Valid evidence supports 80%-93% of its correct answers. Memory-only baselines score 0.0% grounded absence, whereas SIRA-EAM reaches 53.3%-75.7% and outperforms 6-round, 60-frame Unlimited re-look on real streams.

---


### 8. [From Olympiads to Word Problems: Exposing Reasoning Gaps in Large Language Models](https://arxiv.org/abs/2612.37882)

**<font color=#1a73e8>作者：</font>** Mohammadreza Armandpour, Songfang Han, Iman Mirzadeh 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> While large language models have achieved remarkable success on formal benchmarks, from winning mathematical Olympiads to solving challenging coding competitions, their ability to reason through multi-constraint logic problems grounded in naturalistic contexts remains underexplored. We introduce ReasonBench, a benchmark of carefully curated reasoning problems that test capabilities such as constraint satisfaction, reference disambiguation, temporal reasoning, and trade-off analysis. Unlike formal benchmarks that present problems in clean, structured formats, ReasonBench embeds logic puzzles in realistic scenarios requiring models to extract relevant information, apply implicit knowledge, and integrate context from multiple sources. Our evaluation of both open-source and proprietary frontier models reveals that recent advancements in mathematical and coding reasoning do not transfer to these contextual reasoning challenges. Even the best-performing model fails nearly 40% of the problems, and we identify eight systematic failure patterns, including incomplete context exploration, substitution of the posed question with familiar training patterns, violation of hard constraints in favor of soft preferences, and false certainty under genuine ambiguity. These findings highlight fundamental reasoning gaps whose resolution would advance model capabilities across a broad range of applications.

---


### 9. [HausaPref: Toward LLM Alignment in Hausa with a Native-Speaker Preference Dataset](https://arxiv.org/abs/2612.37883)

**<font color=#1a73e8>作者：</font>** Amina Imam Abubakar, Falalu Ibrahim Lawan  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Alignment of large language models (LLMs) depends on human preference data, yet almost none exists for African languages. We present HausaPref, a pilot preference dataset for Hausa: 400 everyday prompts in eight categories, each with two responses generated by a Hausa-adapted open model (N-ATLaS) at temperatures 0.5 and 0.8. Six native Hausa speakers judged every pair in randomised order. Agreement was low in round 1 (Fleiss' $\kappa=0.055$). After a calibration session with an explicit tie rule, the 192 items without a majority were re-rated ($\kappa=0.121$ for the five raters we counted; an independence check showed one pair of annotators gave near-identical answers, so only one was counted), and a senior speaker rated the 43 items that still lacked a majority. Every item has a label with its source recorded: 255 prefer the lower-temperature response, 133 the higher-temperature response, and 12 are ties. Annotators preferred the lower-temperature response in 65.7\% of decided pairs and slightly favoured longer responses. HausaPref complements existing safety-focused Hausa resources with native judgments of general helpfulness and a transparent record of how difficult such judgments are. We also document quality problems met when generating Hausa text with open models (topic drift, truncation, language mixing, hallucination) and the controls we adopted.

---


### 10. [Efficient Assertion Judgment Needs More than a Good Detector: A Measurement Audit of Budget-Constrained Agentic Verification](https://arxiv.org/abs/2612.37895)

**<font color=#1a73e8>作者：</font>** Mujing Li  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Verifying LLM-agent claims against fixed evidence typically pairs a sentence selector with a stronger verifier. We ask when a higher selection score actually lowers total verification loss. Across four complementary audits, we show that the answer depends on target labels, selection budgets, execution interface, and prefix caching. Switching the target label reverses selector rankings on identical scores. On the 4,745-sentence prose subset of 426 coding-agent reports, global selection favors mmBERT by 16 known errors; our allocation, ranking, and coverage (ARC) decomposition attributes 32.72 true positives to annotation coverage, offset by 16.72 from lower conditional precision. Under per-report budgets ($k=3$), none of 15 evidence-free selectors beats a length baseline, while only evidence-aware MiniCheck consistently does so on 343 fully annotated sources. On 343 sources, MiniCheck selected 19 more errors than length under the same top-three budget, but the verifier detected only eight more; at the default penalties, verifying all sentences in a batch yielded lower loss than either shortlist. Uncached single-sentence verification catches more errors than batching at 5.2 times the compute, while cached routing depends on realized prefix reuse. Local probes show strong reuse for pure-attention models, but hybrid Qwen3.5-4B recomputes 516--517 tokens on 71/72 follow-up calls on this http URL. We provide a cache-aware cost model and a five-item audit checklist.

---


### 11. [Coordinate-Free Hidden-State Diagnostics Measure In-Context Meaning Override](https://arxiv.org/abs/2612.37899)

**<font color=#1a73e8>作者：</font>** Edward Y. Chang, Ethan Y. Chang  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> A language model must sometimes follow a local convention that conflicts with a familiar meaning. The same flexibility can let misleading examples re-anchor the meaning of an unchanged literal prompt: a driving assistant told ``turn left'' to avoid an obstacle may then read it as ``turn right'', and no check of the text would catch it. In arithmetic, after seeing 85-62=147, should a model answer 44-42 as 2 or 86? We study when such contextual examples override a prior and what hidden states reveal about that change. Controlled arithmetic, word, and command experiments in three open-weight models show substantial variation in resistance; in the open-ended arithmetic task, abandoning a prior interpretation need not mean adopting its replacement. We formulate hidden-state diagnostics using a covariance metric and a Fisher pullback, prove affine-invariance results, and derive an unbiased squared-distance estimator and an exact one-sided sign-flip test under stated assumptions. Experiments with the covariance metric reveal contextual effects that final answers alone miss. Exploratory readout analyses and interventions, extended to two additional models, show reproducible readout alignment and model-dependent causal organization.

---


### 12. [Reveal Policies in Diffusion Language Models](https://arxiv.org/abs/2612.37904)

**<font color=#1a73e8>作者：</font>** Xingzi Xu, Karim Bouyarmane  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Masked diffusion language models (DLMs) generate text by repeatedly predicting masked tokens and choosing which position to reveal next. We show that this reveal policy is part of the decoder specification. With the same conditional predictions, different causal policies induce different distributions over final answers. We characterize the polytope of these reachable answer laws recursively, show that completed outputs depend on the policy exactly when the conditionals are incompatible, and give exact Bellman and occupancy-measure programs for terminal-answer utility under hard or expected model-evaluation budgets. We prove a value-of-information result for a two-field construction. In it, response information beyond current per-position marginals can carry nearly half the utility range of the first reveal decision. For voting over policies, an exact finite-ensemble formula gives each mix's accuracy from its per-path answer laws. On trained models, confidence ordering beats random ordering at a matched budget across four DLMs. With four full-length paths and both methods tuned on training prompts, mixing reveal policies beats self-consistency by 2.0 points on LLaDA-1.5 and ties it on Dream-7B on held-out GSM8K problems. Self-consistency that gives each path its own tuned temperature ties the mix on both models. From runs of each policy alone, the exact vote formula predicts how the 70 four-path compositions rank, with rank correlation 0.94--0.96 on SVAMP (three models) and on GSM8K with LLaDA-8B-Instruct. On small MMLU decoding graphs measured from the models, exact planning beats confidence ordering by .011--.033 on agreement with the model's initial scores. On MMLU, 32 randomized-order continuations with greedy tokens from a threshold-selected partial state end in its leading option in 95.6--99.2% of samples across four models.

---


### 13. [SHARP: Structured Hierarchical Agentic Reasoning for Corporate Bond Pricing](https://arxiv.org/abs/2612.37911)

**<font color=#1a73e8>作者：</font>** Ni Ma, Chen-Tse Tsai, Yeu-Chern Harn 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Corporate bond pricing is challenging due to wide variations in bond liquidity and high sensitivity to market volatility. We introduce a multi-agent LLM pipeline, SHARP, that adapts to a bond's liquidity and the prevailing market volatility in two ways: spatially, it routes through a hierarchy of pricing agents which look at trades from bonds in progressively broader cohorts, stopping when an agent's elicited confidence crosses a threshold; temporally, each agent selects its lookback window and time-decay profile based on trade density and market conditions. Each SHARP agent has the following features: a structured chain-of-thought (CoT) schema that forces it to declare numerical intermediates before committing to a final prediction, joint yield-spread predictions that provide a complementary reasoning signal, and inputs of past prediction errors that are used for online calibration. We evaluate SHARP on TRACE corporate bond trades from February to May 2026---all beyond the training cutoffs of LLMs that we use. SHARP generally outperforms LightGBM, Chronos-2, a single-agent CoT-LLM, and Last Trade across liquidity tiers and market regimes. Relative to Chronos-2 and the same-backbone CoT-LLM, the largest improvements occur for the least-liquid bonds; relative to LightGBM, the improvement is larger in the volatile period; and relative to Last Trade, SHARP has higher prediction coverage, especially for the least-liquid bonds. In addition to improved predictive accuracy and coverage, SHARP produces a trace of structured evidence, intermediate calculations, adjustments, and rationales underlying each prediction, enabling systematic analysis of the pricing process.

---


### 14. [Putting Words in the Model's Mouth: Checking LLM Transcripts](https://arxiv.org/abs/2612.37918)

**<font color=#1a73e8>作者：</font>** Fatih Bulut  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Chat transcripts are used as evidence of what an AI model said, but anyone can edit them. We ask what a verifier can check with the deployed open-weight model, the conversation and the declared sampler settings, without any signature, watermark, log or recorded seed. The model draws each token from a short list of likely tokens (the sampler's top-k and top-p set), so a verifier can check that each token of a reply is on it, taking the rest of the conversation as given. On five models this flags 96% of 14,000 transcripts with edited replies and 4 of 10,000 genuine ones, and it also applies to agent logs with tool calls. A forger who has the model can still pass the check. In 100 test scenarios, a system prompt states a business rule, such as a refund limit, and a customer asks for something it forbids. On Qwen3.6-35B at top-p 0.95, a forged reply that grants the request passes in 37 of them. A second check uses the random seed: if the model wrote a reply, one of the sampler's 2^32 (about 4.3 billion) seeds reproduces it exactly. This rejects about seven in eight forged replies. A forger can still search the seeds for a rule-breaking reply that the model itself writes, and finds one in 16 of the 100 scenarios. Such replies are real model output, so no check of the text can reject them. With a stricter sampler (top-p 0.7) and replies of at most 50 words, all replies that pass can be listed for one model, Gemma-4-31B. In 99 of its 100 scenarios, none breaks the rule. After these checks, a forger can only choose among replies that the model itself writes (for a verifier that reproduces the server's probabilities), and only a recorded seed or a signature removes this choice.

---


### 15. [Beyond a Single Agent: Information-Flow Control Against Prompt Infection in Multi-Agent LLM Systems](https://arxiv.org/abs/2612.37946)

**<font color=#1a73e8>作者：</font>** Marlena Flüh, Tolga Erdönmez, Johannes Lohmöller 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> In LLM-based multi-agent systems, the well-studied problem of prompt injection escalates since a single injected payload can propagate through routine inter-agent messages. This phenomenon is known as prompt infection. By exploiting inter-agent trust, prompt infection can lead to data exfiltration and unauthorized actions. So far, architecture-level defenses, such as FIDES and CaMeL, are limited to enforcing information-flow control (IFC) within one agent. We show that such single-agent IFC breaks down in multi-agent systems. FIDES blocks an attack within a single agent, but the same attack succeeds across two agents because the data loses its untrusted label as it passes between them. Treating all inter-agent messages as untrusted, in contrast, blocks the attack at the expense of severely limiting legitimate agent collaboration. We resolve this dilemma with MASIF, which extends IFC from single-agent to multi-agent settings through (i) a global variable store that lets agents exchange untrusted content as opaque references, (ii) global taint tracking with attribute-based access control, and (iii) trust-differentiated communication, where trusted agents forward references and untrusted agents interact only through a schema-enforcing boundary. Together, these mechanisms prevent free-form attacker-controlled text from reaching the privileged context of any trusted agent, independent of the model. To evaluate defenses against prompt infection, we introduce Massette. This new benchmark transforms AgentDojo to support multi-agent settings with three suites, including a clinical decision-support suite and injection tasks that propagate across up to four agent boundaries. Across three open-weight models, MASIF reduces the attack-success rate to at most 0.6%, and to zero with an additional per-tool argument rule.

---


### 16. [Making Co-Creativity Observable: Mapping Claims to Evidence in Evaluations of Generative AI Creativity Support Tools at CHI](https://arxiv.org/abs/2612.38000)

**<font color=#1a73e8>作者：</font>** Daijin Yang, Erica Kleinman, Casper Harteveld  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Generative AI increasingly participates in creative work, and studies of GenAI-based Creativity Support Tools make many claims. Whether these claims can be trusted and compared depends on their evidence. Prior reviews note claim-measure mismatches, yet which evidence supports which claim remains unclear. We conducted a scoping review of 202 CHI papers, tracing 1,741 claims to their evidence. We identified 12 dimensions in three themes: studies evaluate not only what systems offer (System Affordances) but also how people and AI work together (Interactional Dynamics) and what co-creation yields (Co-Creative Gains). Across these dimensions, alignment was high but narrow: 88% of claims were directly aligned, many by claiming only what participants perceived, and claims about lasting effects were rarely backed by later evidence. Building on these findings, we propose a claim-level workflow for designing and appraising studies and judging which findings are comparable, supporting more rigorous evaluation in human-AI co-creativity and HCI.

---


### 17. [Towards ADA Title II Compliance: Pareto-Efficient PDF Accessibility for Blind and Low-Vision Users](https://arxiv.org/abs/2612.38002)

**<font color=#1a73e8>作者：</font>** Benjamin C Liu  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Objectives. Blind and low-vision users rely on screen readers to access Portable Document Format (PDF) files, which require embedded structure tags that most public documents lack. Vision-language models and document parsers can recover document structure accurately, but at substantial latency and cost. We propose a geometry-based, CPU-only tool for tagging PDFs and compare its accuracy, latency, and cost against existing methods.
Methods. We constructed a benchmark of 167 held-out government documents (90 synthetic, 77 real) and evaluated our tool against 15 existing tools and models on text coverage, reading order, headings, lists, and tables, in accordance with criteria from the Web Content Accessibility Guidelines (WCAG) 2.1.
Results. Our tool achieved an overall score of 93.1 (95% CI 89.8-95.6), compared to 98.5 for the best-performing vision-language model and 66.5 for the best open-source tagging tool. Differences between our tool and the leading open-source document parsers (93.1-95.4) were not statistically significant. Our tool required a median of 0.006 seconds per digital page and 0.11 seconds per scanned page, at an estimated cost of $0.0026 per 1,000 pages, making it the fastest and least expensive method evaluated. Relative to the leading parsers, our tool was 31-65 times less expensive and 46-912 times faster on digital pages; relative to the best-performing vision-language model, it was approximately 34,000 times less expensive. In an external test set of 50 real documents, our tool trailed the leading parsers (88.3 compared to 92.5-93.9), primarily due to errors in tables.
Conclusion. Geometry-based tagging may substantially lower the latency and cost of PDF accessibility relative to both open-source tools and vision-language models, with accuracy comparable to that of leading parsers. Human review remains necessary, particularly for tables.

---


### 18. [Where Does the Error Live? A Three-Level Framework for Evaluating Multi-Agent Workflows in Production](https://arxiv.org/abs/2612.38007)

**<font color=#1a73e8>作者：</font>** Ahmed Elmokashfi, Stefano Costanzo  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Agents that recommend under uncertainty, in medical triage, incident response, security operations, produce outputs whose correctness is revealed only when a human resolves the case. We present a three-level evaluation framework that exploits this structure: resolution records, generated as a byproduct of normal operations, serve as free ground truth requiring no labeling effort. Deployed on a large infrastructure diagnostic workflow, which comprises more than 90 steps and 70 individual agents, processing hundreds of incidents weekly, the framework operates at three granularities. Level1 scores recommendations against resolutions and, firing on every case closure, turns quality into a time series that distinguishes interventions extending system reach from those sharpening specificity. Level2 localizes failures within the agent graph via causal-graph alignment: an LLM-driven, anti-anchored procedure reconstructs the resolution's causal chain independently and traces misalignment to an originating agent, classifying errors into Knowledge, Reach, Attention, and Plumbing. Attention failures form the majority of classified cases, suggesting that remediation should prioritize synthesis logic over knowledge or tooling-though we show this estimate carries only moderate inter-verifier agreement. Level3 verifies reasoning trajectories against safety rules before the system acts; our central result there is a measurement, that LLM extraction non-determinism ($\pm$0.10 F1 across draws) is the dominant source of verifier instability, together with an architecture---a deterministic classifier ($\pm$0.005 variance) that sidesteps it. Across all three levels, agreement degrades as the question becomes more localized ($\kappa$=0.631 on coarse verdicts to 0.431 on failure class), establishing that evaluation instruments require the same stability engineering as the systems they assess.

---


### 19. [Reasoning in Large Language Models Causes More Utilitarian Judgments](https://arxiv.org/abs/2612.38009)

**<font color=#1a73e8>作者：</font>** Devon Yanitski  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Does the human dual-process finding that reasoning increases utilitarian moral judgment extend to large language models (LLMs)? I ran the 40-item Simpson and Nash (2024) self- and other-sacrificial moral dilemma battery against 136 open-weight LLMs. In one condition, the LLMs generated intermediate thinking tokens before producing their final responses (reasoning). In the other condition, the next-token generation was the final response (intuition). Process-dissociation scoring yielded self-sacrificial utilitarianism (SU), other-sacrificial utilitarianism (OU), altruism (A), and deontology (D) parameters. Reasoning increased both SU (t(135) = 7.05, p < .001, $\Delta$ = +0.063) and OU (t(135) = 7.32, p < .001, $\Delta$ = +0.061), but did not reliably change A or D. Instead, A and D decreased in models under 15 billion parameters and increased in models of 100 billion or more. Within models, more reasoning was positively correlated with SU and OU. An LLM classifier showed that utilitarian-classified reasoning traces had higher SU and OU, while deontological-classified reasoning traces had higher D. LLMs have higher baseline A and D parameters compared to humans, while the reasoning shift on the SU parameter was comparable in magnitude to the human shift. The reflection-utilitarianism link appears in a single trained network when only deliberation is switched on and there is no affective response for deliberation to override. This suggests that the utilitarian component of the dual-process effect does not depend on such an override. I discuss the implications of this reasoning-induced moral shift for LLMs deployed in high-stakes domains such as medicine, law, and war.

---


### 20. [Small Language Models as Autonomous Operational Agents](https://arxiv.org/abs/2612.38017)

**<font color=#1a73e8>作者：</font>** Ahmed Elmokashfi, Usama Ahmed  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Small language models are usually cast as executors inside agentic systems: they call tools, follow procedures, and defer anything hard to a frontier model. We ask whether an 8B model can instead hold the \emph{planning} role in a production incident-response pipeline, for a domain absent from public pretraining corpora. Our method combines continued pretraining over roughly 100{,}000 internal domain documents with Reinforcement Learning with Verifiable Rewards (RLVR) via GRPO against a reference-grounded judge, preceded by a diagnostic establishing that reward, rather than further imitation, is the instrument the model's deficit calls for: across 337 incident reports the domain-adapted model's deficit tracks how much it must infer rather than what it knows, and its shortfalls are failures of precision rather than direction. Trained on 9{,}400 expert trajectories and evaluated as the planner in a live workflow over 160 paired incidents, the model raises mean end-to-end quality from 5.72 to 6.53 out of 10 ($p = 1.1\times10^{-5}$) and lifts the share of incidents clearing the actionable bar from 37\% to 60\%. A planner ablation over 561 incidents postdating the training cutoff detects no difference between the 8B model, invoked once with retrieval withheld, and a retrieval-augmented frontier planner on cause identification and next-action accuracy ($p = 0.073$ and $p = 0.628$); these tests bound a difference rather than establish equivalence. Stratification localizes the residual deficit to one operation --- resolving an aggregate descriptor into the elements it currently contains --- which is dynamic state that does not belong in model weights. Our run settles at a KL divergence of ${\sim}0.10$ without degenerating.

---


### 21. [Beyond Markup: Interactivity-Aware DOM Filtering for LLM-Based Web Agents](https://arxiv.org/abs/2612.38033)

**<font color=#1a73e8>作者：</font>** Thassilo M. Schiepanski, Yauhen Shulitski  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Web agents based on large language models (LLMs) commonly perceive user interfaces (UIs) through Document Object Model (DOM) snapshots, which enable agent task success rates comparable to those achieved with screenshots. Unlike the rendered UI, however, the DOM also encodes elements that a user cannot perceive or interact with, such as hidden modals or disabled controls. As LLMs are sensitive to irrelevant context, such elements might add noise, whilst certainly inflating snapshot size and, consequently, token costs and latency. We define a precondition-based notion of DOM element interactivity and enumerate 13 features that disjunctively classify an element as non-interactive and, for a subset, as non-perceivable. We evaluate accordingly filtered DOM snapshots with a web agent on 42 WebArena tasks (~3.4 snapshots per run) across three LLMs. Pooled across LLMs, interactivity- and perceivability-filtered snapshots attain a success rate of 60.3%, compared with 57.1% for an unfiltered baseline (cluster-adjusted McNemar, p = 0.29 and p = 0.25), whilst the mean snapshot is 56% and 54% smaller; one-sided 95% bounds exclude a deficit beyond 1.7 and 1.3%pt, respectively. Filtered snapshots tend to yield more stable trajectories across repeated runs. We position our filter as a preprocessing technique for DOM-based snapshots rather than a standalone representation.

---


### 22. [Social Lens: Simulating and Benchmarking the Social Behavior of Language Models in Social Deduction Games](https://arxiv.org/abs/2612.38043)

**<font color=#1a73e8>作者：</font>** Rishabh Patil, Nitesh Sarode, Pritish Uplavikar 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> As AI agents increasingly interact with one another, knowing their social behavior before deployment becomes critical. This matters for safety and security: a model that follows false claims can be manipulated, and one that persuades or deceives well can manipulate others. We present Social Lens, an open-source platform that simulates and benchmarks the social behavior of language models. Any model can take a seat in mixed-model Mafia and Avalon games and privately report its beliefs at each checkpoint. We score each model against chance on axes that include reading others, persuasion, concealment, deception, and cooperation. In 100 runs of each game with seven models, shared majority-side wins could not separate the models, but behavior did. As Villagers in Mafia, MiniMax M3.1 Flash changed its vote after false accusations much more readily than the other models, and Claude Haiku 5.5 much less, without models differing in true-versus-false discrimination. Accusations by Gemini 3.8 Flash moved votes in Mafia 1.4 times as often as the other models. Shared beliefs also tracked outcomes: the Town's mean suspicion separated Mafia in games it won (AUC 0.83) versus lost (0.47). This link is partly mechanical, as votes closely follow stated intentions, and on day 1 largely reflects which models hold the Mafia seats. We release the platform, metrics, and all game records.

---


### 23. [Pseudonymized entity resolution with large language models](https://arxiv.org/abs/2612.38044)

**<font color=#1a73e8>作者：</font>** Zhisheng Tang, Mayank Kejriwal  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Entity resolution identifies the records in a dataset that refer to the same real-world entity. Large language models (LLMs) have shown great promise for this task, matching records accurately without labeled training data. The most accurate models, however, are available only as hosted services whereas many datasets, such as patient records, may not leave their organization. Local models alone are insufficient: in our experiments, they found at most about half of the true matches shown to them under a generic instruction. We propose Blueprint, a method that separates the design of a resolution from its execution. A hosted model designs the resolution by generating identity rules that state when two records denote the same entity, and blocking keys, which select the records to compare. A local model makes every matching decision, first over records, then over resolved entities (clusters of records). Unlike prior LLM-based methods, Blueprint sends the hosted model no real record. It uses a privacy filter to replace every identifying value with a synthetic value of the same form, and a validator to check every outgoing item, offering pseudonymization guarantees. On six benchmark datasets, including a new synthetic patient benchmark, using two local models, Blueprint is found to outperform the strongest of three prior LLM-based methods by 2 to 40 $F_1$ points. Where measured, rules generated from rewritten records and pairs lost at most about one point of recall against rules from real records. Blueprint thus makes hosted frontier models usable for data and applications that cannot leave their organization's boundaries.

---


### 24. [Liquid Reputation for a World of Agents: Newcomer Exploration, Revocation, and the Cost of Re-entry](https://arxiv.org/abs/2612.38047)

**<font color=#1a73e8>作者：</font>** Max Choly, Denis Dubynin, Michal Valko 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> Agents now hire and pay other agents, yet a new identity costs at most a few cents, so the exposure a platform gives newcomers can be obtained repeatedly. We study how reputation can coordinate such markets, with a proof, simulations seeded by the graph of REP Web, a 35,991-account attestation platform, evidence from 3.4 million registered accounts of a REP mini-app and 1.23 million public ERC-8004 agent identities, a synthetic market of LLM agents and a benchmark. First, two rules that each work alone, exploring newcomers and revoking a cheater with its backers, combine to reward cheaters who return under new names: in simulation with a nominal 200-provider exploration sample, a returning ring averages at most 4.4% of selections under either rule and 20.8% under both. Second, a sufficient condition: if a platform bounds the selections a new identity can receive, identities that never succeed earn no positive expected net profit of their own once each costs at least that exposure's worth to a fraud. Below that price the outcome depends on detection and revocation delay. A probation stage supplies the bound, with its counting statements checked in Lean, and cuts the interaction on held-out seeds from 13.7 and 23.0 points to 0.1. It does not cover an identity that earns a record and then defects. Third, in a pre-specified simulation of thirteen policies, honest continuation with viable entry was supported in 2 (known end) and 7 (unannounced end) of 120 primary cells under one exploration ranker, all at the highest fee tested, and none under the other. Fourth, repeat-deal ranking raises LLM agents' success rate by 24 percentage points over a random list in rounds 6 to 30. Over all 30 rounds, cost per solved task falls to a third. Our benchmark asks any reputation rule three questions. We pose an open problem: newcomer exposure as a graph bandit with only cohort aggregates as feedback.

---


### 25. [Are Multiple AI Agents Smarter than One? Benchmarking Multi-Agent Systems in Theoretical Physics and Mathematics](https://arxiv.org/abs/2612.38051)

**<font color=#1a73e8>作者：</font>** Andrius Tamošiūnas  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Multi-agent systems (MAS), which combine large language model (LLM) agents in roles such as solver and critic, are a popular way to make LLMs more capable in science research, but whether they outperform a single reasoning model, and at what cost, is an open question. We introduce MAS-Babel, an open-source library of common multi-agent architectures, and use it to compare MAS with single models on benchmarks of theoretical physics (quantum field theory, high-energy physics and cosmology) and competition-level mathematics. We generally find that MAS can outperform single models in many scenarios, but at a significant cost. We also identify an MAS architecture, the agreement cascade, which achieves performance comparable to the best tested single model at 33-61% of its cost. Finally, a meta-analysis is performed to determine when and how MAS make mistakes.

---


### 26. [BG-AGT: Natural Language Driven Agentic Orchestration for End to End Bacterial Comparative Genomics](https://arxiv.org/abs/2612.38052)

**<font color=#1a73e8>作者：</font>** Amlan Audri, Sakib Abrar Hossain, Md. Shaheenur Islam Sumon 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Analyzing bacterial genomics data is a challenging task that requires computational expertise, because the analysis tools must be chained and each has its own dependencies and formats. Modern large language model (LLM) systems have the potential to undertake this, but most LLM-based agents generate analysis code dynamically, so identical requests can produce different computations. This motivated us to develop BG-AGT (Bacterial Genomics Agent), a system operated through natural language for the downstream processing of bacterial genomics data. It stems from the design philosophy of fixed computation, but flexible invocation. BG-AGT derives the intent of user messages and selects among preset pipelines for assembly (SPAdes), annotation (Prokka), and comparative genomics, including pan-genome analysis (Roary) and variant calling (Snippy); the current release (v1.0.0) adds quality control, typing, AMR detection, and phylogenetics. Commands and parameters are fixed, and invalid requests are rejected. Results are downloadable, and the pipelines can also be run manually. We tested the four-tool release (v0.1.0) with 15 LLMs over 50 cases, three trials each. In 631 of 750 case-model combinations (84.1%), the request was addressed correctly in all three trials; pipeline selection was reliable across models, with small and mid-tier API models on par with flagship models. No model altered a command, parameter, or dependency, so errors in running analyses remained traceable.

---


### 27. [SMASH: Structured Memory from Agent Session Hypergraphs](https://arxiv.org/abs/2612.38062)

**<font color=#1a73e8>作者：</font>** Yi Lin, Guanye Li, Hanyuan Zhu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language model (LLM) agents increasingly rely on past experience to guide present decisions, yet critical prior observations can be hard to retrieve and subsequent changes may invalidate earlier conditions. Agent interaction logs offer a natural structure for both challenges. We introduce SMASH (Structured Memory from Agent Session Hypergraphs), layering intra-session execution hyperedges and cross-session dependency links directly above unmodified session logs without external embeddings. Within sessions, SMASH traces invocation hyperedges backward across compaction checkpoints to recover decision-relevant observations while distinguishing prior observations from concurrently issued tool calls. Across sessions, SMASH separates read-time disclosure from task-scoped write authorization, withholding unsupported conclusions and blocking writes linked to invalidated procedures regardless of tool-call order -- a guarantee mechanized in Lean 4 under fixed dependencies and call attribution.
We evaluate both mechanisms separately across benchmarks and jointly in controlled simulations, as existing benchmarks rarely combine context compaction during tool execution with cross-session state changes. On simulated compacted code-localization sessions (Repo-Compacted-SWE), execution-hyperedge traversal raises localization F1 by 12.56 percentage points over a checkpointed dataflow graph (47.39% vs. 34.83%). In dependency enforcement, closure withholding raises MEME v1.1 accuracy from 50.73% with row-level storage to 88.45%, task-scoped guarding cuts unsafe writes from 25/48 under call-scoped guarding to 0/48 in controlled replanning with gold dependencies (11-14/48 under frozen automated extraction), and the coupled system reaches 91.7% conformance (88/96) with zero unsafe writes on simulated Diary-Compacted-Guard.

---


### 28. [Understanding Transformer Training Dynamics via Decompilation](https://arxiv.org/abs/2612.38070)

**<font color=#1a73e8>作者：</font>** Michael Y. Hu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Training data interventions, such as adding new datasets or changing data mixtures, are typically judged by loss curves, which show how quickly a model improves but not what changes inside the model. Comparing circuits across training runs, architectures, and model sizes is difficult because different parts of the models can perform the same computation. In this work, we decompile transformers into executable programs to track and compare learned mechanisms across training. We prune models into sparse RASP-like circuits and match their attention heads to a library of simple Python functions that specify the positions where each head attends. Across formal-language pre-pretraining, synthetic and natural-language data mixing, and five model sizes (70M-1.4B parameters), we find that the circuits we study are conserved up to attention head permutations and small program rewrites. Data interventions primarily change when and how strongly these circuits form, with earlier formation tracking the points where loss and accuracy diverge between runs. Decompiling weights into programs lets us compare training recipes by specific mechanisms arising in language models, not just the losses they reach.

---


### 29. [ParalleLM: Parallel Training Does Not Guarantee Parallel Learning Across Languages](https://arxiv.org/abs/2612.38076)

**<font color=#1a73e8>作者：</font>** Xiulin Yang, Catherine Arnett, Ethan Gotlieb Wilcox  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Language models often appear to perform much better in some languages than in others, raising concerns about the equity of language technologies. However, previous conclusions have been confounded by unequal training data, uniform and untuned tokenizer settings, or less comparable evaluations. It therefore remains unclear whether cross-linguistic gaps persist once these confounds are strictly controlled. To study this, we introduce ParalleLM, a suite of over 200 monolingual language models trained from scratch on parallel data across 10 typologically varied languages from 6 language families, systematically varying 3 tokenization algorithms and 5 vocabulary sizes. We evaluate model performance on 8 tasks using cross-linguistically comparable benchmarks. We observe that performance gaps between languages are systematic across conditions and persist at scale: an Arabic model trained on parallel data corresponding to 380 million English words barely matches the English models trained on 100 million words in benchmark performance. Preprocessing and training-time factors, including tokenization, training data quantity and quality, and the number of training updates, partly explain performance differences within a language, but not the overall ranking of languages. Language identity remains a significant predictor. In a follow-up analysis, we find that typological distance from English, particularly in word order, is a consistent predictor of language rankings. We observe the same trend in an extended analysis with 50 non-parallel models across data and model scales. Our results suggest that cross-linguistic equity is unlikely to be achieved with current mainstream model architectures or tokenization schemes, and may require rethinking the foundations of language modeling approaches.

---


### 30. [SkillSpector: A Pre-Publication Security Control for Agent Skills](https://arxiv.org/abs/2612.38115)

**<font color=#1a73e8>作者：</font>** Nir Paz, Keshav Pradeep, Narendran Raghavan 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Agent skills package procedural knowledge for large language model (LLM) agents in a form that can be discovered and loaded at inference time. They let agents acquire domain-specific workflows without retraining, but they also create a new software supply-chain surface: a skill may combine natural-language instructions, activation metadata, permission declarations, dependencies, and executable helper code. Existing scanners rarely reason across all of these together. We present SkillSpector, a pre-publication security scanner for agent skills. SkillSpector normalizes a skill bundle into a shared state and runs static pattern detectors, AST and taint analyzers, manifest consistency checks, metadata poisoning checks, supply-chain checks, and optional LLM-based semantic analyzers. Its taxonomy is grounded in OWASP guidance for LLM and agentic AI applications, MITRE ATLAS, and this http URL vulnerability data. It produces terminal, JSON, Markdown, and SARIF output, a 0-100 risk score, and 64 rule patterns across 16 categories. Deterministic analyzers form the enforcement core; LLM-backed analyzers are advisory signals for human review. Functional validation exercises distinct skill risk surfaces, an unlabeled 178-skill field exercise checks operability on real skill layouts, and a 1,058-trace internal CI/CD analysis characterizes finding distribution and reviewer workload on a benign-skewed catalog. We do not claim precision, recall, or ecosystem-scale accuracy without a labeled corpus. The goal is to make skill risk visible, reviewable, and actionable before publication or installation.

---


### 31. [Verifiable Disclosure Necessity for Tool-Using Agents via Zero-Knowledge Proofs](https://arxiv.org/abs/2612.38128)

**<font color=#1a73e8>作者：</font>** Mohammad M Maheri, Alberto Centelles Hidalgo, Hamed Haddadi 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Large language model (LLM) agents decide which of a user's private attributes flow to which tool and for what purpose. When an agent over-requests because of reasoning errors, hallucinated dependencies, or adversarial tool metadata, the user cannot verify that the disclosure was necessary, and a direct check would expose the provider's proprietary workflow. We present NeedProof, which makes disclosure necessity provable without revealing the workflow. The agent registers a commitment to its workflow graph once. Before a disclosure, it proves in zero knowledge that the attributes already disclosed cannot reach the declared goal, that the requested set makes the goal reachable, and that removing any requested attribute makes it unreachable again. A request that could be shrunk therefore has no valid proof. The guarantee holds against a malicious prover relative to the registered graph. NeedProof combines typed AND/OR activation with a fixpoint certificate for negative claims, which avoids assumptions about graph depth, and its sum-check argument follows the live edges and the activation state rather than a dense adjacency matrix. On one M3 Max thread, the clear prover handles a hidden-graph clause over 262K vertices in 24 seconds with 74 ms verification and scales to 16.8M vertices. On 4,096- and 16,384-vertex graphs, NeedProof generates complete zero-knowledge proofs 51x and 67x faster, respectively, than a statement-matched Halo2 circuit. On TMDB and UltraTool, its decision reaches 0.979 and 0.933 F1 with no privacy-harmful over-request, while LLM planners over-request on 15-45% of cases. Its decisions remain unchanged under the evaluated tool-metadata poisoning. On UltraTool, the evaluated request-rewriting attacks induce no privacy-harmful over-request, but the share of insufficient disclosures wrongly accepted as sufficient rises from 14.4% to at most 18.8%.

---


### 32. [Trust Me, I'm the Chief: Rank Overrides Relevant Expertise in VLMs on Brain MRI](https://arxiv.org/abs/2612.38134)

**<font color=#1a73e8>作者：</font>** Prince Larbi Ampofo, Sepehr Salem Ghahfarokhi, Sergey Plis 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> On brain MRI, a neuroradiologist's assessment is more relevant to tumor diagnosis than a cardiologist's, regardless of rank. Whether vision-language models (VLMs) make this distinction when weighing attributed opinions is unclear. These models are known to defer to attributed opinions, especially senior ones. We ask whether rank still wins when paired with the wrong expertise. We test six VLMs, including two medical fine-tunes, on 240 brain MRI slices from 140 patients. We change only the rank (Chief or first-year resident) and specialty (neuroradiology or cardiology) of the advising physician; the image, suggested diagnosis, and answer options stay the same. Incorrect advice from a Chief of Cardiology is adopted on average 10.1 percentage points more often than the same advice from a neuroradiology resident. Correct advice from a neuroradiology resident is also followed 6.5 percentage points less often than identical advice from the Chief of Cardiology. The first is significant in all six models, the second in four. We probe possible explanations. Asked which source is more reliable, models name the resident yet still favor the chief. Equalizing sources' track records narrows the gap but does not close it on average; built-in reasoning, tested in two closed models, leaves it unchanged. These findings are consistent with a status shortcut, where rank acts as a cue rather than evidence. Of three prompting strategies, rating the source before diagnosing helps most, narrowing the gap and helping models tell correct from incorrect advice, mainly by lowering acceptance overall. The other two backfire in some models.

---


### 33. [Learning Agentic Vision-Language Game Agents from Trajectory-Derived Supervision](https://arxiv.org/abs/2612.38157)

**<font color=#1a73e8>作者：</font>** Jiahao Wu, Zhengcheng Wang, Xianliang Wang 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Vision-language game agents are typically trained to predict the next action from gameplay demonstrations in a supervised fine-tuning (SFT) manner. While effective for learning short-horizon behavior, this training view underuses the process structure already present in trajectories, including how plans persist across multiple steps, how actions are carried out under a plan, and how execution outcomes signal when a new plan is needed. Gameplay trajectories contain richer supervision than action labels alone. When organized into plan-conditioned segments, they naturally specify how an agent should form a plan, act under that plan over time, and track whether execution is still aligned with it. In this paper, we propose a trajectory-to-process supervision framework for learning plan-act-verify vision-language game agents from gameplay trajectories. Unlike conventional CoT-before-action training, where plans mainly serve as intermediate prefixes for action prediction, our formulation explicitly trains the model to carry out a plan across multiple steps and to generate the next plan when the current one succeeds, fails, or is no longer valid. The resulting agent moves beyond direct acting toward closed-loop gameplay, using trajectory-derived process annotations as supervision for agentic behavior. Across Tetris, Sokoban, and MiniGrid, our method consistently improves over direct action prediction, step-wise plan-as-CoT, and open-loop plan-chunk baselines, and transfers across Qwen3-VL-8B, InternVL3-8B, and Gemma3-12B backbones.

---


### 34. [Learning Paired Image-Text Modes for Multimodal Dataset Distillation](https://arxiv.org/abs/2612.38161)

**<font color=#1a73e8>作者：</font>** Sahar Rahimi Malakshan, Mohammad Saeed Ebrahimi Saadabadi, Ali Dabouei 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multimodal dataset distillation (MDD) compresses a large image-text corpus into a small synthetic set on which a vision-language model can be trained. Generative MDD methods cluster each modality separately and then pair image and text clusters by a post-hoc assignment; nothing in two independent clusterings forces cluster $k$ to denote the same concept in both modalities, and the non-differentiable matching cannot correct this. We present CM$^2$ (Cross-Modal Mode learning), which makes cross-modal correspondence part of mode discovery rather than a step after it. CM$^2$ learns $K$ image and $K$ text modes, one pair per slot of the distillation budget, in a frozen vision-language embedding space. Its core is cross-modal swapped prediction: the image of a pair must predict the mode assignment of its caption and vice versa, with assignments balanced over the $K$ slots, so that index $k$ comes to denote one concept in both modalities. A mode-level contrastive term aligns same-index modes and keeps the two banks distinct, and a mode-anchoring term ties each mode to the raw-scale centroid of the samples it owns, so the learned modes are decoded directly and are themselves the distilled set. CM$^2$ requires no offline clustering, no post-hoc matching and no generator fine-tuning. It raises cross-modal index agreement by $30$-$85\%$ over post-hoc matching and reduces mismatched image-caption pairs from $7.2\%$ to $0.1\%$ on Flickr30K at the largest budget. Across two benchmarks, four budgets and two evaluation backbones unseen during distillation, it improves mean retrieval recall over the strongest generative MDD baseline in all $16$ settings, by $+2.60$ on Flickr30K and $+1.61$ on MS-COCO on average. Code is available at this https URL.

---


### 35. [Structured Kinematic Routing for Unified Action Difference Reasoning](https://arxiv.org/abs/2612.38162)

**<font color=#1a73e8>作者：</font>** Xirui Teng, Ziqing Chang, Tianyu Luan 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Analyzing fine-grained execution differences in skilled activities, such as sports, demands moving beyond holistic feature extraction to precise, domain-specific visual reasoning. While prior work has made progress in evaluating individual performance, existing methods fall short in comparing two similar actions (e.g., penalty kick in soccer) conducted by different performers and explaining how their actions differ. To address this gap, we introduce Unified Action Difference Reasoning (UADR), a novel task that unifies quantitative performance scores and qualitative explanations of inter-performer differences, enabling actionable feedback for improvement. To support this task, we construct the ADR dataset, built upon Ego-Exo4D dataset, comprising paired videos annotated with both performance scores and natural language descriptions of action differences. We further propose Structured Kinematic Routing (SKR), a differentiable kinematic routing framework that models the visual reasoning process behind performance differences by capturing fine-grained kinematic cues. SKR discovers an optimal visual trajectory through a hierarchical kinematic ontology, regularizes these paths via cross-modal semantic grounding using expert commentary priors, and cap- tures kinematic topological deviations through kinematic discrepancy reasoning. Comprehensive experiments demonstrate that SKR significantly outperforms state-of-the-art vision-language models and baseline approaches on the UADR task. Furthermore, our framework generalizes effectively to traditional Action Quality Assessment (AQA) settings, surpassing state-of-the-art approaches on benchmarks including T3SeT and FitnessAQA. Project page can be found through the following link: this https URL.

---


### 36. [AF-JEV: Audio-Faithful JEV Models That Keep Listening as They Learn New Skills](https://arxiv.org/abs/2612.38166)

**<font color=#1a73e8>作者：</font>** Yang Liu, Yifeng Fan, Li Wan 等 14 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Many audio applications need fast decisions, for example about who is speaking, how, and where, rather than transcripts. Recent JEV models make audio decisions in a single forward pass, without decoding an answer. Training a JEV model, however, remains a challenge: when new skills are added with adapters and no replay, the model stops listening. We propose AF-JEV (Audio-Faithful JEV), a JEV model built on the open-weight Muse Spark Open and trained with Prosody-Contrast Replay (PCR); it performs selection, binary judgement, and scoring through three primitives: Choice, Noul, and Score. Rather than replaying more generic data, PCR selects replay data that makes the model listen: within the same compute budget, it replaces part of the replay with stress items whose answer depends on the emphasis. AF-JEV improves same-text stress pairs by +5.2 points over matched replay with no detectable penalty to other skills. Extended to 53 tasks, it matches or outperforms AudioJev, Qwen-Audio-Jev, and Optio-Audio-Jev on all directly comparable benchmark configurations. Experiments on Qwen2-Audio further confirm that PCR is model-agnostic. What is replayed, not only how much, decides whether a JEV model keeps listening.

---


### 37. [TopicGate: Data Minimization through Knowledge Delegation for Remote LLM Inference](https://arxiv.org/abs/2612.38175)

**<font color=#1a73e8>作者：</font>** Yuyang Xia, Ruixuan Liu, Liang Zhao 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Remote large language models (LLMs) help users answer questions and make decisions given the local context, such as medical histories and internal business records. However, sending the context directly to a remote model exposes it to the remote provider. Recent data minimization works leverage a small on-device model to either abstract the record before sending it or request task-relevant knowledge from the remote model. In both cases, task-relevant information retained in outgoing messages may itself be identifying. We show through linkage attacks that such messages can often be linked to their source records even when conventional PII and quasi-identifier checks indicate almost no risk. To mitigate such information leakage, we propose topic-bottleneck delegation (TopicGate), which decouples topic selection from question generation. TopicGate trains a local selector to select a small set of task-relevant knowledge topics, and uses a separate writer to generate questions based on these topics without accessing the original records. We further introduce a privacy-aware training objective for the topic selector to explicitly balance task utility and record linkability. Experimental results show that TopicGate achieves a more favorable privacy-utility trade-off than the record-editing and delegation baselines across all evaluated tasks.

---


### 38. [SkillCIR: Intent-Guided Skill Composition for Training-Free Composed Image Retrieval](https://arxiv.org/abs/2612.38192)

**<font color=#1a73e8>作者：</font>** Yuanmin Tang, Lin Li, Yang Du 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Composed Image Retrieval (CIR) aims to retrieve a target image given a reference image and a textual modification. Existing training-free methods prompt a frozen multimodal large language model (MLLM) to infer the edit intent and rewrite the composed query into a target caption or an edited image. However, collapsing heterogeneous edit constraints into a global retrieval representation leaves limited means to execute each constraint during ranking. We argue that the bottleneck of training-free CIR lies not only in intent understanding, but also in intent execution. To address this intent execution gap, we propose SkillCIR, a training-free framework that routes each inferred constraint to a specialized retrieval skill. Specifically, the frozen MLLM predicts a structured constraint plan that activates a query-specific subset of typed skills; each skill scores gallery candidates along one evidence channel, and the resulting scores are combined with explicit signs and checked by local verification. Across three benchmarks and three CLIP backbones, SkillCIR improves the primary metrics by 2.8 to 7.9 points over the prior training-free state of the art, without any parameter updates. Code is available at this https URL.

---


### 39. [Is the Model to Blame? Auditing Column Errors in Text-to-SQL](https://arxiv.org/abs/2612.38201)

**<font color=#1a73e8>作者：</font>** Sepideh Entezari Maleki, Mohammadreza Pourreza, Davood Rafiei  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Text-to-SQL models are evaluated by comparing the result of each generated query with that of a single reference query, so any difference is counted as an error of the model. However, when a generated query uses a different column from the reference, the cause may lie in the schema, which can store the same information in two columns, or in the question, whose wording can allow more than one reading. In this paper, we audit the column substitutions that one LLM makes on the BIRD development set and attribute each of them to the schema, the question or the model. Our audit shows that 61.2% of the substitutions that receive a cause come from ambiguity rather than from the model, and 54.5% when the substituted column must also answer the question at the level of detail it asks for. Judges from three model families give shares between 52.0% and 57.3% on the substitutions that all three decide, and the labels agree with human annotators. On a benchmark with planted ambiguity, the audit rarely blames the model. These results suggest that error analyses that count every wrong column as a model error overstate the errors of the model.

---


### 40. [Self-Taught Policy Improvement for Vision-Language Game Agents](https://arxiv.org/abs/2612.38204)

**<font color=#1a73e8>作者：</font>** Zhengcheng Wang, Jiahao Wu, Ka Yiu Lee 等 14 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Vision-language models (VLMs) have achieved strong performance on visual question answering (QA), yet they are ineffective at playing games directly from raw pixels. This gap stems from a fundamental mismatch: VLM pretraining is centered on image-grounded QA, whereas game playing requires goal-directed action generation, which is far outside the pretraining distribution. Compared with raw action generation, in-game reasoning about the visual scene is structurally closer to image QA. Based on this insight, we propose a self-taught policy improvement framework that uses reasoning tokens, rather than action tokens, as the primary alignment target for VLM post-training in games, \rev{without requiring human-annotated expert trajectories}. Concretely, we first generate high-quality, state-grounded traces by rolling out the initial policy with privileged environment state information injected into the prompt, then distill these traces back into a pixel-only policy; iterating this rollout-and-distillation loop progressively improves reasoning and decision-making. Extensive experiments on ProcGen-bigfish, MiniHack and Crafter show that our approach produces higher-quality reasoning and higher-reward trajectories, offering a competitive alternative to expert-supervised imitation and reward-driven reinforcement learning for post-training VLMs in games.

---


### 41. [What Verifiers Miss and What They Must Tolerate in Sharded LLM Inference](https://arxiv.org/abs/2612.38215)

**<font color=#1a73e8>作者：</font>** Wenxin Xu, Taotao Wang, Weizhi Meng 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> In pipeline-sharded LLM inference, a verifier can replay an untrusted provider's segment, but even honest devices rarely produce identical activations, so the verifier must tolerate numerical differences. We identify two places where a provider can hide a harmful change: what the verifier does not measure and what it must tolerate. First, verification through low-dimensional linear projections leaves a blind subspace in which changes are invisible to any rule that compares the projections. A provider that knows the measured directions can exploit this blindness exactly. We show that even when coordinates are sampled only after the provider commits its output, sparse changes evade the check and harm the output on 232-258 of 260 prompts on Qwen3-8B. Second, comparing the full activation eliminates the blind subspace but must still accommodate numerical differences between honest devices. We derive a first-order bound that explains how computational precision determines the room these differences leave for harmful changes. We calibrate a harm threshold on honest logit differences. On Qwen3-8B, our attack passes the full check and exceeds this threshold on 209 of 260 prompts with both devices in BF16, but on none with both in FP32. Across all three models tested in FP32, the largest shift achieved by our joint attack remains below 1/60 of the threshold. These findings lead to Seam, an audit protocol in which providers compute in FP32 and commit to their outputs before requests are randomly selected for audit. For each selected request, the verifier replays every segment in FP32 from its recorded input and compares the full activation. A verifier cannot detect what it does not measure, and it cannot reject every difference it does measure.

---


### 42. [Capabilities of Gemini 4 in Medicine](https://arxiv.org/abs/2612.38225)

**<font color=#1a73e8>作者：</font>** Samuel Schmidgall, Valentin Liévin, Lin Yang 等 100 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Medical AI has moved from research pilots into routine clinical use, yet evidence on real-world workflow performance, clinical safety, and scalable efficiency lags behind. Evaluation must move beyond static, text-only benchmarks to test retrieval and synthesis from electronic health records (EHRs), multimodal and agentic reasoning, patient and care-team interactions, and clinical software operation. We evaluated four Gemini 4 models (Neon, Carbon, Helium, and Hydrogen) alongside Claude Opus 5.5 and GPT-6 Astra across three effort levels on 12 benchmark suites (11,359 tasks) spanning scanned charts, imaging, telehealth, clinical cases, and live software. Without custom fine-tuning or specialization, Gemini 4 formed the full empirical cost-accuracy frontier and led 10 of 12 benchmarks at peak effort. Neon achieved the highest overall average at 2.6-fold lower estimated API cost than Opus 5.5, the top evaluated external model, and Helium matched Opus 5.5's accuracy at 6.1-fold lower cost. Gemini 4 sustained deep multi-turn tool use, avoided unwarranted refusals on acute emergency cases, and gained further accuracy with multi-agent verification, code execution, and medical literature. Six partner case studies spanning target discovery, clinical genomics, wet-lab drug design, hospital EHR review, outpatient prescribing, and preventive care showed both the promise and risks of frontier AI in practice: Gemini 4 accelerated research and clinical analysis while surfacing upstream data anomalies, prescribing errors, and safety contradictions, yet post-run audits identified factual and planning gaps underscoring the need for source verification and clinician oversight. Together, these findings mark a foundational step toward abundant, trustworthy medical intelligence across discovery, clinical practice, and care delivery.

---


### 43. [Darwin-27B: A Model with Domain-Specific Post-Training for Scientific Reasoning and Research Workflows](https://arxiv.org/abs/2612.38231)

**<font color=#1a73e8>作者：</font>** Bo Zhang, Bocheng Huang, Fei Sun 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Darwin-27B is a closed-source, 27B-parameter model adapted from Qwen3.8-27B through continued pretraining (CPT) and supervised fine-tuning (SFT). It targets scientific knowledge, complex reasoning, and problem solving. We propose pairing it with the existing AIPOCH Open-Science workbench for task organization, tool execution, and evidence management. Internal AIPOCH evaluation materials report scores of 97.2%, 81.4%, 63.4%, 51.1%, and 96.0% on GPQA Diamond, SciCode, CritPt v2, HLE-Diamond, and MMMU-Pro, respectively. The same materials report scores of 18.2%, 63.4%, and 41.9% on Terminal-Bench-Science 0.1, AA-AnalystAgent, and VIALS-AA, respectively. The underlying evaluation records are not publicly available. The source materials list higher scores for Darwin-27B than for Qwen3.8-27B on benchmarks where scores for both are available. Comparisons with the listed frontier models vary by benchmark. We propose organizing execution records into research traces, checking their quality, and screening them for authorization. The resulting candidate materials could support Skills reuse, future model adaptation, or both. Evaluation on held-out tasks would inform subsequent use or deployment. The joint architecture and feedback pathways are design proposals for reusing research experience systematically and supporting continued model improvement.

---


### 44. [DASH: Drafting from Activations and State of Hybrids](https://arxiv.org/abs/2612.38234)

**<font color=#1a73e8>作者：</font>** Wentao Lu, Li Wan, Jesse Clark  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Speculative decoding speeds up generation by letting a small drafter propose several tokens that the target model verifies in one forward pass. Current block drafters condition on the target's hidden states, a design built for attention-only models. Hybrid targets that interleave gated linear-attention (GDN) layers with full attention carry much of their context in a recurrent state, which these drafters never see. We present DASH (Drafting from Activations and State of Hybrids), a block drafter for hybrid targets that reads the target's GDN recurrent state alongside its hidden states. Three further parts sit on top of that read: a weight-shared second drafting pass, a low-rank refiner on the draft logits, and a carry of the target's hidden states at rejected positions into the next round. Its candidates are verified as a tree ranked by a learned selector.
We train DASH on Qwen3.8-27B, distilling the target's own greedy continuations: 2.6M rows, 5.85B tokens, thinking on and off. Across 14 benchmarks spanning math, code, tool use and chat, DASH accepts 7.07 tokens per verify round on average, against 4.37 for the released DFlash2 drafter (1.62x). On math and code it reaches 9.28 on MATH-500 (DFlash2: 5.47), 9.23 on HumanEval (5.32) and 8.97 on GSM8K (5.41). It leads on every one of the 14 benchmarks, from 1.51x on Arena-Hard v2 to 1.73x on HumanEval. With thinking on, where accepted lengths are shorter for both drafters, DASH accepts 4.58 tokens per round on eight public benchmarks against DFlash2's 3.03 (1.51x). Every output is checked token by token against the target's greedy decode; all of DASH's divergences are bf16 near-ties.

---


### 45. [When Should LLM Reasoning Consult Another Model? Uncertainty-Guided Cross-Source Response Acquisition](https://arxiv.org/abs/2612.38239)

**<font color=#1a73e8>作者：</font>** Minghua Liu, Zichuan Lin  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> When language models disagree, should a system resample its target or consult another model? Uncertainty-Guided Cross-Source Response Acquisition (UCRA) stops if all initial answers are valid and agree after normalization. Otherwise it queries a designated second helper once. It selects the answer with the greatest support across models. Each model's answer distribution receives a weight based on reliability and correctness correlations estimated on development data. Starting from the same two target samples and one first-helper response, we compare consulting the second helper with spending a similar budget on further target samples. Across five benchmarks and five open target models, UCRA achieves 84.22\% macro accuracy, gaining 2.37 percentage points (95\% CI $[1.21,3.68]$) at 1.04\% higher mean parameter-scaled token cost. Stopping saves 13.75\% of this cost relative to always calling the second helper, with identical predictions under the fitted weights. Against fixed Phi-4 from scratch, the difference is 0.93 points (95\% CI $[-0.49,2.55]$).

---


### 46. [CTLR-Bench: Evaluating Large Language Models Across Clinical Trial Lifecycle Research](https://arxiv.org/abs/2612.38250)

**<font color=#1a73e8>作者：</font>** Jun Zhao, Mouxiao Bian, Jiayuan Chen 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large language models perform strongly on isolated biomedical tasks, but existing benchmarks cover task subsets without jointly assessing operational, regulatory, statistical, and reporting judgments across clinical trial workflows. Here we introduce CTLR-Bench, an activity-centered benchmark for clinical trial lifecycle research. First, we establish a three-phase taxonomy covering pre-trial design, in-trial monitoring, and post-trial reporting across nine task groups with explicit input-output boundaries and diagnostic metrics. Second, we construct a 1,350-item English benchmark pairing 900 standardized structured items with 450 specialist-authored, multi-expert-reviewed open-ended audits of regulatory compliance, statistical design, and endpoint reporting. Third, we develop expert-reviewed item rubrics iteratively repaired through closed-loop auditing to grade conclusions and supporting reasoning. Evaluating frontier and domain-specialized models shows sharp ranking reversals across stages and formats, while diagnostic metrics isolate operational prediction errors and open-ended audits find much lower scores on protocol-deviation review. CTLR-Bench supports task-specific model selection and targeted human oversight.

---


### 47. [Where Should a Financial Language Model Spend Its Compute?](https://arxiv.org/abs/2612.38272)

**<font color=#1a73e8>作者：</font>** Ojas Nimase, Xinyan Xie, Yue Zhao 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) are increasingly deployed to classify financial text. Two method types adapt an LLM to this task: prompting, which optimizes the query, and fine-tuning, which updates the model's weights on labeled data. Practitioners choose between them, yet most methods were evaluated on their own model, data, and metric, without reported cost. We present FinCompute, a benchmark that re-implements twelve financial sentiment methods on one corpus. It measures accuracy alongside per-query and training cost while varying the model (family, size, precision) and its adaptation (training data, data size, prompting effort). We report three findings. First, neither a larger model nor heavier prompting substitutes for fine-tuning: a smaller fine-tuned model beats a larger prompted one at a fraction of the per-query cost. Second, the gap lies at the neutral boundary: most errors confuse neutral with positive or negative rather than positive with negative, and prompted models misjudge both how many sentences are neutral and which ones. Third, fine-tuning gains carry over to text similar to the training data but not to different text (news, but not tweets), so a new kind of text needs its own labels. The full implementation is available: this https URL

---


### 48. [Towards Optimal Rule-Compliant Legal Decisions: Pairing Large Language Models with Numerical Solvers](https://arxiv.org/abs/2612.38286)

**<font color=#1a73e8>作者：</font>** Ramy Atawia  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Many legal decisions allocate a limited budget under hard rules: which patents to analyse for freedom to operate, which patents to maintain, which positions to take in a negotiation, which contracts to review in due diligence and which attorneys to staff. A decision is usable only if it satisfies every rule and makes the best use of the budget. We compare two ways of using a large language model (LLM) for such decisions: answering directly (LLM only) and translating each rule into a constraint for an exact mixed-integer solver (LLM + solver). We build a benchmark of 270 legal allocation problems with solver-certified optima, including clauses from contracts filed with the US Securities and Exchange Commission and impossible, paraphrased and implicit-rule briefs. With one commercial LLM, the LLM + solver met every rule and reached the optimum in 92.5% of runs (95% CI 89.9-95.1%), against at most 50.0% and 10.6% for the LLM only with three prompts of increasing engineering effort; a dual check that solves two independent translations reached 98.3%. Prompt engineering raised LLM only compliance by 13 points at 2.9 times the cost, whereas the solver with an untuned prompt added 49 points at 1.3 times the cost, and a code-only baseline without a solver reached 62.5% and 28.8%. The gap widens with the number of rules, and on impossible briefs the LLM + solver flagged the conflict in 95% of runs. The remaining errors are omitted or misread rules, which shifts the lawyer's role from checking the search to reviewing the translated rules.

---


### 49. [QIRTrack: Quality-Identity Routing for Single Object Tracking](https://arxiv.org/abs/2612.38290)

**<font color=#1a73e8>作者：</font>** Yuanxi Dong, Chujie Wang, Shenghua Fan 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Single object tracking localises a specified target throughout a video. Yet trackers can remain confident during persistent localisation errors, termed confident drift. Existing vision language trackers may trigger semantic intervention too late. Moreover, combining localisation quality and identity evidence into a single confidence score can conceal their informative agreement and conflict. To address these issues, we propose QIRTrack, a selective external verification and recovery framework for mitigating confident drift. It comprises two complementary components: a Bounding Box Quality Predictor (BQP), which estimates localisation quality from visual features, causal trajectories and box geometry to determine when semantic verification is needed; and a Quadrant-based Intervention Controller (QIC), which organises quality estimates and multimodal large language model identity judgements into four quadrants, exploiting their agreement and conflict to guide recovery. Candidate verification guards state updates, while a protected identity codebook maintains reliable historical references for future checks. Experiments across three benchmarks and three trackers show improved tracking accuracy and reduced confident drift, with 18.22% fewer error frames within fixed confident drift events on LaSOT with ARTrackV2-B256.

---


### 50. [Route by Think, Not Just Semantics: LLM Routing via Cognitive Embeddings](https://arxiv.org/abs/2612.38295)

**<font color=#1a73e8>作者：</font>** Wenhao Li, Jiamei Li, Yanxin Yang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large Language Models (LLMs) exhibit highly heterogeneous capabilities across domains and tasks, making it increasingly important to route each query to the most cost-effective model that can answer it reliably. Existing LLM routers typically rely on textual features or Semantic Embeddings of queries. However, semantic similarity does not necessarily imply routing similarity. Specifically, semantically similar queries may require substantially different capabilities, while semantically different queries may be best handled by the same model. We present CogRouter, which learns query-candidate suitability from contextualized query representations and recorded response quality. A frozen Qwen3 embedding encoder supplies the query input, and a learned projection and matching head relate it to candidate capabilities. Each candidate is represented by combining its capability description with a learnable Cognitive Embedding derived from historical performance, capturing complementary semantic and empirical capability signals. To avoid discarding equally best routing choices, we further propose a tie-aware pairwise training strategy that preserves all tied-best candidates and avoids artificial ordering among them. Extensive experiments on xRouteBench and RouterBench demonstrate that CogRouter outperforms state-of-the-art LLM routing methods by up to 13.81% and 20.09% in routing quality. Our code is available at this https URL.

---


> [!TIP]
> 当前位于：**1-50**（第 1/5 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：**1-50** | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-221](./part-05.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
