# 🧠 大模型相关研究 | 2026年12月09日

> 本类共 **558** 篇论文：已确认 **525** 篇，待复核 **33** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**501-550**（第 11/12 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | **501-550** | [551-558](./part-12.md)

---

### 501. [LLMs Hallucinate by Construction: The Neuroscience of Confabulation, Cortical Mitosis and Strange Dreams](https://arxiv.org/abs/2612.11563)

**<font color=#1a73e8>作者：</font>** Frederick von Rönge  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Standard autoregressive language models bind memory, reasoning, and speech inside a single residual stream terminated by final layer normalization. In this paper we show that hallucination is not a memory-storage defect: even with 100%-accurate associative memory, confabulation is manufactured by single-stream normalized geometry. Curbing it requires pre-readout resonance and surround gating, surgical division into two asymmetric hemispheres, and offline chimeric dreams. Across 33 multi-seed ($n=3$) 4,000-step WSD runs (11 arms, 34M params) and 7 baselines in a 512-token, 10-session world with zero [IDK] token, LayerNorm erases the 21% to 48% radial norm deficit on unseen entities (post-LN 0.995 to 0.999) despite $99.96 \pm 0.04$% to $100.00 \pm 0.00$% Kanerva recall, inflating noise $1.29\times$ to $1.92\times$ and driving $69.4 \pm 10.0$% median false confidence ($85.8 \pm 1.7$% stolen attributes). Weight-space orthogonalization (Muon NS-5) is the spectral dual: flattening singular spectra $3.0\times$ to $5.5\times$ lifts $34\times 34$ math (7.06% to 9.09%) while inflating $1 - \mathrm{AUROC}_{\mathrm{unk}}$ by $2.5\times$ to $3.4\times$. Surgical Cortical Mitosis cleaves a parent into $M=2$ asymmetric lobes (PKM left lobe on $16\times 24$D Kanerva cells; GeGLU/$\mathrm{ReLU}^2$ right lobe on a $4\times 96$D lens learning negative Mexican-Hat surround in 21/21 runs, $\tanh(\gamma_{\mathrm{hol}}) = -0.511$ to $-0.584$) under PMAX-2026 + PMIN and Strange Dreams, beating 8-expert ApexMoE 3-for-3 on $34\times 34$ math ($9.09 \pm 1.38$% vs. $7.28 \pm 1.16$%), cutting collision-perplexity SD $14.6\times$ ($11.67 \pm 0.45$), preventing $436\times$ to $802\times$ JEPA collapse, and reproducing callosal disconnection cliffs.

---


### 502. [Armil: Verifiable Recursive Self-Improvement of AI Infrastructure](https://arxiv.org/abs/2612.11567)

**<font color=#1a73e8>作者：</font>** Xingyu Yi, Chen Zhao, Yunshen Zhou 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language models can now optimize the kernels and runtimes that execute them, enabling an optimizer to accelerate its own infrastructure across rounds. Yet when a model runs on and inherits its own modifications, gating promotions solely by aggregate metrics admits silent numerical errors that corrupt the baseline and lock out later repairs. We introduce Armil, a system for verifiable recursive self-improvement (VRSI). In Armil, a self-hosted optimizer improves its own execution stack and continues on each promoted version only after independent operator verification by Aritheia and promotion by Armil's automated controller. In serving, DeepSeek V4.1 Flash ran on and autonomously improved its own eight-GPU stack across 11 promoted versions while preserving a 1M-token context. Throughput rose 10.17x under adaptive trial lengths (75.40 to 766.51 correct answers per minute at concurrency 128), and replay time across 128 of the optimizer's own tasks fell by 88.5% (493.3 to 56.7 s, 8.70x). In training, Claude Fable 5.1 accelerated two of four TPU workloads by 1.61x to 1.64x while passing gradient and validation-loss checks. On VRSI-Bench, four controlled faulty candidates passed replay or output tolerances but failed Aritheia, while both accepted the valid fusion. Across three generations, replay screening promoted a faulty backward kernel and its compiled form, then rejected the correct repair at 0.96x speed, raising final validation loss by 9.1-9.5%, whereas Aritheia rejected the fault in generation 1 and matched baseline loss. Together, these results show that pairing closed-loop self-hosted optimization with independent verification and automated promotion enables an optimizer to safely compound its own execution speed across generations.

---


### 503. [What Matters Right Now? Unpacking Attention Misalignment in Multi-Turn Human-AI Interaction](https://arxiv.org/abs/2612.11568)

**<font color=#1a73e8>作者：</font>** Yang Liu, Bo Wang, Enxi Wang 等 13 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> AI assistants often produce on-topic responses packed with content outside a user's immediate attention, forcing users to sift for what matters. This attention misalignment creates substantial communication friction and collaborative cost. To study this problem, we formulate the User Attention Prediction task and construct a 40,375-turn real-world benchmark, testing whether models can anticipate user focus against the explicit focus in each follow-up reply. This focus falls before the end of the reply in nearly half of all turns, concentrating interaction friction while new post-focus content sees under 1% proactive uptake. Controlled multi-turn experiments further show that limiting per-turn reception degrades task success and can collapse collaboration, whereas front-loading precisely predicted focus without altering reply text cuts dialogue turns and restores completion. Yet current methods struggle to predict user focus accurately. All evaluated LLMs score below 46% in top-1 hit rate on such mid-response turns, where accuracy does not reliably scale with general capability. User profiling, long-term memory, and personal agent frameworks likewise yield limited gains. Supervised fine-tuning captures partial signal, yet introduces position shortcuts and catastrophic forgetting. Together, these findings show that anticipating what matters to users right now remains a key challenge for attention-aligned interactive AI.

---


### 504. [PartBloom: Structure First, Detail Blooms](https://arxiv.org/abs/2612.11570)

**<font color=#1a73e8>作者：</font>** Yuanbo Lyu, Zhiheng Li, Saining Zhang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Generating high-quality 3D assets with explicit part structure from a single image remains challenging. Existing part-aware generation and decomposition methods often require subsequent completion to recover hidden part geometry or exhibit limited generalization across diverse object structures. Recent advances in agentic 3D modeling enable flexible semantic decomposition and structural planning, but generating detailed geometry and high-fidelity appearance through programmatic operations remains challenging. We introduce PartBloom, a framework that combines the structural reasoning of an LLM agent with pretrained 3D generative priors. The agent plans semantic parts and constructs coarse geometry through programmable voxel operations, iteratively reviewing and repairing the results using visual feedback. A generative refinement stage then enriches geometry and appearance while preserving part identities and structure, followed by fused decoding into separate, closed part meshes. Extensive experiments demonstrate that PartBloom achieves strong part-level structural accuracy while preserving the visual fidelity of the underlying 3D generative model.

---


### 505. [The Evolution of the Artificial Pin Factory: Selection Spreads a Division of Labor Among Large Language-Model Agents Where It Pays](https://arxiv.org/abs/2612.11587)

**<font color=#1a73e8>作者：</font>** Kevin Vallier, Alejandro Bernardin, Kaveh Pourvand 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Our hopes of aligning AI agents with human goals increasingly depend on how their interactions with one another are organized. Yet the organization of AI-to-AI networks will be too complex to design directly. Any viable solution to the alignment problem would have to rely to a very significant extent on social evolution. This paper represents an early step in this endeavor. We placed groups of AI agents in a limited selection environment where we chose the performance benchmark. Within those groups, a division of labor spread where it improved performance. Every group consisted of identical copies of one language model, and they began by voting on answers to each puzzle. We also wrote certain roles: proposers, judges, and devil's advocates. We deployed an evolutionary algorithm that kept the groups that solved the most puzzles and copied them with small random changes to their rules. Selection operated only on the organization of the groups rather than the individual AI agents themselves. The groups divided their labor much like humans in the pin factory that Adam Smith depicted in The Wealth of Nations. On easy puzzles, voting persisted. On puzzles of middling difficulty, which a single agent often struggles to answer correctly, a division of labor spread because it improved performance. On trap puzzles, where the majority is often wrong, most groups came to include a devil's advocate. When our algorithm chose which groups to copy at random rather than by performance, most groups continued to vote regardless of puzzle difficulty. Our evidence comes chiefly from one model, GPT-6 Luna. Dividing labor did not produce gains across all the models we tested. Even so, our results suggest that selection among groups of AI agents can favor predefined specialized roles, including the devil's advocate role. This could have serious consequences for productivity, innovation, and alignment.

---


### 506. [LLM agents refine a single-site water model](https://arxiv.org/abs/2612.11592)

**<font color=#1a73e8>作者：</font>** Alexander Zhao, Achuth Chandrasekhar, Dariush M. Heiranian 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Automated fitting can tune the parameters of an interatomic potential, but changing its functional form requires diagnosing why a model fails. We report a proof of concept in which large language model (LLM) agents refine the single-site mW water potential through repeated cycles of proposal, molecular dynamics testing, diagnosis and model freezing, with humans approving each launch. Starting from a polynomial representation of mW, the agents added a coordination embedding and flexible radial terms for pairwise interactions, then pursued a remaining thermal-response error through coefficient optimization, independent agent reviews and falsification tests. The resulting model, LLM-mW, retains the accuracy of mW for ambient structure and energetics, with the density at 298 K within 0.1% of water, the enthalpy of vaporization within 1.2% and a slightly lower radial distribution function error. It gives an isothermal compressibility of $46.4\times10^{-6}$ bar$^{-1}$ at 298 K, against 45.3 for water and 19.5 for mW, exhibiting a substantial improvement over the original mW model. Among properties never used in fitting, it places the density maximum at 278.5 K, against 277 K for water and below 253 K for mW, predicts the density at 1000 bar within 0.3%, and gives an ice I$_h$ density of 0.916 g cm$^{-3}$, against 0.917 for ice and 0.979 for mW. The agents attributed the remaining expansion error to the thermal-pressure coefficient, which is 4.3 bar K$^{-1}$ in LLM-mW and 5.7 bar K$^{-1}$ in water. A targeted change to three coefficients did not address this deficit. LLM-mW overestimates the melting temperature by about 20 K, with an entropy of melting 17% below experiment, and has a self-diffusion coefficient 2.2 times that of water. We document the agents' decisions, their errors, the human interventions and the computational cost.

---


### 507. [Beyond Error Detection: Uncertainty Reveals Repairability at Tool-Selection Boundaries](https://arxiv.org/abs/2612.11599)

**<font color=#1a73e8>作者：</font>** Wenrui Xu  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> LLM agents that use tools increasingly rely on escalation guided by uncertainty to decide when a stronger LLM should replace a base LLM's action. However, uncertainty indicates where intervention may be needed, not whether it will help: replacement may Repair an error, repeat the same failure, preserve a correct action, or Damage it. At explicit tool selection boundaries, uncertainty contains transition information beyond error likelihood. We decompose escalation value into error opportunity, conditional Repair rate among base errors, conditional Damage rate among base-correct decisions, and the resulting Repair minus Damage Net mass. With LoTIS (Logit-based Tool-selection Intrinsic Signal), a set of four boundary measures derived from logits, we examine three base LLMs and two strong LLMs across three agent tool selection benchmarks. Regions of high uncertainty contain more base errors, and those errors have higher

---


### 508. [The Decodability Assessment Benchmark: Can Language Models Identify the Words a Learner Cannot Yet Read?](https://arxiv.org/abs/2612.11601)

**<font color=#1a73e8>作者：</font>** Moritz Boos, Elena Mwangi, Suzin You 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Early literacy depends on children reading text they can sound out using what they have been taught. Text like this is called decodable. It is abundant in English but scarce in Kiswahili and many other languages used in low- and middle-income countries. Generating decodable text with AI requires a model to judge, for a given learner, which words that learner can and cannot yet decode. The Decodability Assessment benchmark measures this capability. Each benchmark item pairs a text with a learner's knowledge profile, and the model must list every word in the text that the learner cannot yet decode. The correct answers come from a deterministic decodability tool that encodes rules developed with foundational literacy experts, created to align with existing scope and sequence resources for each language.
We evaluated models on 991 English and 1,000 Kiswahili items and report the 45 English and 49 Kiswahili models. We score models by adjusted balanced accuracy (0 = chance, 100 = perfect). The ten best cloud models score between 94.5 and 98.8 in English and between 94.2 and 96.3 in Kiswahili. Models small enough to run on a phone or tablet score at most 35.3 in English and 43.4 in Kiswahili, and most score below 15. The best cloud models are well calibrated to how many words in a text are non-decodable. Mobile and tablet models fail broadly: across difficulty levels, word lengths, and word types, they cannot reliably separate non-decodable from decodable words.

---


### 509. [MIRAGE: Unlocking Proactive Video Understanding from Image Streams](https://arxiv.org/abs/2612.11602)

**<font color=#1a73e8>作者：</font>** Moritz Böhle, Hedi Ben Younes, Hala Chafik 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A streaming video assistant must decide when to speak proactively, and remember what it has seen in the past in a memory-efficient manner. Learning when to speak or remain silent requires dense and fine-grained temporal annotation. To this end, we propose two complementary synthetic data generation pipelines which enable proactive behaviour when used as pre-finetuning: MIRAPIX turns existing image-text datasets into synthetic image streams whose answers and reply times are exact by construction, without the need for reannotation; MIRAVID uses VLMs to generate multi-turn dialogues for the full length of real videos with a modular ``narrate-then-discuss'' approach. To handle long contexts while keeping memory costs low, we convert existing VLMs to ingest the visual stream via cross-attention such that videos are attended one frame at a time; image tokens are thus never stored in the KV cache. We show that the model still carries past visual information through structural text tokens that tag every frame, such as the timestamps. Finally, we propose a standardized evaluation protocol for streaming models, unifying recent benchmarks while being more consistent with real deployment conditions. Our model family, MIRAGE, sets a new state of the art among streaming models on proactive and temporal grounding benchmarks, and is highly competitive on video understanding, across backbones from 0.8B to 9B parameters, while memory stays low over long streams.

---


### 510. [AnyContrast: Representing Anything with General-Purpose Contrastive Supervision](https://arxiv.org/abs/2612.11604)

**<font color=#1a73e8>作者：</font>** Xuanming Cui, Shlok Kumar Mishra, Wentao Bao 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Recent Universal Multimodal Embedding (UME) models have extended representation learning to diverse, instruction-following retrieval tasks. However, existing models still behave like specialists: they rely on a fixed instruction per task and perform well on certain benchmarks and instructions while lagging on others. We introduce AnyContrast, a general-purpose Mixture-of-Experts (MoE) embedder that, following the instruction of each task, unifies bi-encoder retrieval and Jev-style decision making (choosing among options listed in the prompt). Since tasks vary widely in label structure and in-batch false-negative rates, a single loss with uniform negative sampling is poorly suited to unified training; our task-dependent contrastive learning adapts both the loss and the negative sampling to each task's label structure. Trained on only 38M samples, AnyContrast achieves state-of-the-art or competitive results across a broad suite of benchmarks, including multimodal and text retrieval (MMEB-V2, MMEB-V3, MTEB, MVEB, RTEB, MRMR), world-model, vision-language-action (VLA) and fine-grained visual tasks (such as object-intervention, robot-episode and masklet retrieval), and Jev-style decision making (JEVBench, MMLU-Pro, MMMU-Pro).

---


### 511. [Cyber Security in the Age of Attack Agents: A Timeline and Analysis of Agentic Offensive Frameworks, 2024 to 2026](https://arxiv.org/abs/2612.11607)

**<font color=#1a73e8>作者：</font>** Xavier Bellekens  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> The emergence of agentic offensive frameworks, i.e., open-source tools which hand the conduct of an intrusion to a large language model, was a remarkable development which, in the second half of 2026, moved from research prototypes to the routine tooling of cyber-criminals and state-linked actors alike. This shift generated a body of reporting which is extremely dispersed and is published by vendors, laboratories, agencies and scanning projects, each utilising its own vocabulary, fingerprints and counting rules. This paper analyses the rise of agentic offensive frameworks and highlights the range of events reported globally, from the first academic field observation of an attacking AI agent (October 2024) to the agency alerts of late November 2026. To this end, we propose a novel timeline of 51 reported events, where each event is categorised by framework and by the type of observation it relies upon. The analysis shows how, following what appeared to be a large gap between a framework being named in public and its appearance in governmental alerts (approximately one year), this interval reduced to approximately five weeks. The analysis further reveals that published counts of exposed consoles for a single framework differ by a factor of eight, as sources disagree on fingerprints, time windows and the inclusion of honeypot consoles, and that whilst reports examining operator infrastructure agree that agents operate at machine tempo with little human direction, the few reports which test the results claimed by the agents find many of them to be unfounded. The analysis proceeds to utilise one framework as a case study to demonstrate the path from the first public report to an agency alert. Finally, we reflect on the impact on defenders and on the cyber-security workforce, and outline the measurements which are still lacking. The timeline is released as an open dataset.

---


### 512. [What Learned KV-Cache Compensation Actually Repairs](https://arxiv.org/abs/2612.11620)

**<font color=#1a73e8>作者：</font>** Satyam Rai  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Methods that compress the key-value (KV) cache of a pretrained Transformer keep some past tokens and discard the rest, and many add a compact compensation for the discarded tokens, such as their mean key and value. Training-free compensations help little, and the learned ones we designed help only if all compressed layers are calibrated together against the full model's predictions; fitted layer by layer, they give no gain. We ask what such a calibration repairs. Our compensation, CalKV, corrects the discarded tokens' mean key and value with two small networks. Given another document's statistics instead of its own, it keeps 82-92% of its gain, and an adapter of the same size that sees no statistics matches it on both models we tested. What joint calibration repairs is therefore mostly a systematic shift that does not depend on the discarded content, which explains why a recurrent state that stores 65 times more does no better; the document's own statistics add a small, significant part, larger on Qwen3-8B than on Qwen3-0.6B and no larger on Qwen3-14B. The repair is cheap and applies broadly. On Qwen3-8B, without re-tuning, CalKV lowers the loss on tokens that depend on long context by 0.26 nats for RazorAttention at 25% of the cache, a gain that replicates on a fresh held-out set registered in advance and reaches 0.32 nats at 32K tokens, adds 1.2-1.8 points on RULER for RazorAttention and CAKE, improves KVzip, the strongest selector we tested, and carries over to Llama-3.1-8B and Llama-3.2-1B.

---


### 513. [Many Benign Errors are Better than A Few Severe Ones: Evaluating Hallucination Severity](https://arxiv.org/abs/2612.11636)

**<font color=#1a73e8>作者：</font>** Sanjana Ramprasad, Pranav Mani, Chenhao Tan 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Prior work on evaluating factuality in summarization has largely treated hallucinations as binary property, where content is either supported by the reference or it is not. However, modern LLMs increasingly generate summaries that go beyond the literal source, including inferences and implicatures that are only partially grounded in it. The factual severity of such content can vary widely---from benign reasonable inferences to consequential distortions, and a binary label cannot distinguish between the two. We therefore propose a framework for quantifying hallucination severity along two interpretable dimensions: implausibility (how unreasonable a span is given the source or general knowledge) and impact (its potential to mislead or cause harm if assumed true). Applying this framework to obtain annotations on model generations across domains, we find that many hallucinations are both plausible and benign, indicating that not all hallucinations are harmful. We further show that severity-aware evaluation can lead to different model rankings by favoring models that generate benign hallucinations over those producing more detrimental errors, a distinction that conventional evaluation settings fail to capture. Finally, we evaluate LLMs as judges both in detecting hallucinations and rating their severity. While LLM span detection is weak in absolute terms, their severity ratings moderately align with human judgments, suggesting they could assist with fine-grained span annotations. Using our severity framework, we further diagnose failure modes in hallucination detection: LLMs detect egregious errors more reliably than plausible errors, even when the latter are high-impact. Together, these findings argue for a shift toward severity-aware factuality evaluation. We release our dataset publicly (this https URL)

---


### 514. [Outcome-Gated Reread Credit: Zero-Hyperparameter Token-Level Credit Assignment for Grounded RLVR](https://arxiv.org/abs/2612.11646)

**<font color=#1a73e8>作者：</font>** Jinyuan Zhang  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Group-relative RLVR methods such as GRPO and this http URL broadcast a single scalar sequence advantage uniformly across every token of a failed rollout. In grounded generation (tool-log reporting, API function calling, retrieval-grounded summarization), most failures are mixed: one unsupported value or distractor-row copy invalidates an otherwise accurate response, so uniform negative updates penalize supported facts and valid syntax alongside the error span. We introduce Asymmetric-Reread-GRPO (ARG), a zero-hyperparameter token-level credit assignment rule for grounded RLVR. ARG leaves successful rollouts ($A_i > 0$), homogeneous groups ($A_i = 0$), and parse failures uniform, invoking a frozen single-pass reread span tagger (zero generated tokens, zero new trainable parameters) solely on syntactically valid mixed-group failures ($A_i < 0$). Given token unsupported probabilities $p_{it} \in [0, 1]$, ARG applies centered weights $w_{it} = 1 + p_{it} - \bar{p}_i$, preserving exact mean-one conservation, strict bounds $[1/T_i, 2 - 1/T_i]$, and flat invariance ($p_{it} \equiv c \Rightarrow w_{it} \equiv 1$). Theoretically, failure-only centered credit separates errors from syntax and supported values, whereas circular-shift controls add variance with near-zero signal ($-\Delta_p/(T_i-1)$), value-slot masking yields zero within-value separation, and symmetric reweighting adds false-positive variance at twice the cost. Across 252 isolated runs and 102,224 verified predictions (Qwen2.5-1.5B/3B, Llama-3.2-3B, unseen-API calling, and zero-shot RAGTruth), ARG raises accuracy by +7.42 pp ($p_{\mathrm{Holm}} = 0.039$) and cuts commissions by -8.58 pp on 12/12 seeds ($p_{\mathrm{Holm}} = 0.0024$) over Uniform, while beating Circular-Shift (-11.10 pp), Value-Span-Only (-10.77 pp), and StringMismatch (-13.31 pp) at 1.39% online overhead and zero collapses.

---


### 515. [SWELL: Distilling LLM Judgment of Corporate Disclosure into Persistent Equity Characteristics](https://arxiv.org/abs/2612.11667)

**<font color=#1a73e8>作者：</font>** Olivier Gandouet, Paul Kelendji, Armelle Jezequel 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Quantitative equity research increasingly requires company characteristics defined by complex semantic conditions, for example material adoption of generative AI tied to business strategy. Because these conditions resist encoding as structured ratios or keyword rules, they rarely become maintained, point-in-time variables. We present SWELL, a pilot application that translates natural-language intents into persistent equity characteristics at a low marginal cost, which makes a hypothesis about disclosure about as cheap to test as a ratio. SWELL distills an LLM's judgment on a small passage sample into a lightweight classifier over frozen embeddings, which then propagates that judgment across the disclosure corpus and subsequent filings without further LLM inference. An equity research team has used SWELL on S&P500 annual filings since December 2025, as a screening instrument and as a source of findings; each characteristic is validated against conventional factor exposures, temporal persistence, and external market sensitivities before promotion. Against an exhaustive LLM reading of every passage on sixteen intents, the distilled classifier is the closest of the methods with no recurring cost on fifteen; across the production library it exceeds embedding retrieval on 91% of intents (61 of 67) under company-grouped cross-validation. The characteristics are persistent, and about half of their variance lies outside standard style and sector factors. We describe the system, the governance controls the pilot surfaced, and the work that remains before broader deployment.

---


### 516. [HIVE: Graph-Valued Probabilistic Latent Memory for Cooperative Multi-Agent Language Models](https://arxiv.org/abs/2612.11675)

**<font color=#1a73e8>作者：</font>** Omer Haq  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Beyond scaling individual model capacity, we investigate scaling intelligence through learned organization, coordination, and collective adaptation. Multi-agent language model systems typically communicate by decoding internal representations into language and re-encoding the resulting messages. We hypothesize that a learned latent communication medium can improve this information-computation trade-off by integrating distributed evidence in a persistent representation and directly modulating agent computation. We introduce HIVE (Hierarchical Intelligence via Emergence), an architecture for collectively adaptive language models in which a persistent probabilistic latent graph assimilates distributed experience and generates distinct SALM-style adaptations of individual observation and policy networks. The graph decouples the number of latent nodes from the number of agents and permits heterogeneous backbones, directed communication and shared uncertainty. We derive the unrestricted joint law and its independent first-order, fixed-connectivity and deterministic specializations, and develop Bayesian filtering, sequential importance sampling, variational learning and joint policy optimization. Shared graph uncertainty can induce action dependence even under conditionally independent policies. HIVE provides a framework for studying distributed memory, latent communication and collective adaptation. This is an architectural and mathematical preprint; empirical evaluation is ongoing.

---


### 517. [The AI Efficient Market Hypothesis: Ensemble Arbitrage and Model Monoculture](https://arxiv.org/abs/2612.11677)

**<font color=#1a73e8>作者：</font>** Surbhi Goel, Meena Jagadeesan, Michael Kearns 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> In a competitive market for AI models, should it be possible to substantially outperform the best single model at a given price simply by combining cheaper models already on the market? Motivated by the no-arbitrage principle underlying the efficient market hypothesis from finance and economics, we formulate the AI Efficient Market Hypothesis (AIEMH): at any snapshot in time, simple ensembling methods that respect a given per-query inference budget should yield little improvement over the single-model cost--performance frontier at that budget. We investigate what assuming the AIEMH implies about the underlying models on or near the frontier, and show across three common families of ensembles---voting, routing, and verified selection---that a no-arbitrage condition forces concrete forms of model monoculture.
Specifically, a lack of arbitrage opportunities using voting ensembles implies that the mistakes of jointly affordable models must be concentrated on a small fraction of queries and forces them to share a large hard core of mutually difficult queries. A lack of arbitrage opportunities under routing ensembles precludes the existence of specialist models with substantial advantages on common, recognizable query categories. A lack of arbitrage opportunities using selection with a reliable verifier or judge forces high rates of systemic failure in which all models err on nearly the same queries.
Together, these results offer a market-based explanation for correlated model failures that applies even for models that do not share the same training data or architecture. We study quarterly snapshots of commercial language models on the MMLU benchmark, which validates our theoretical findings. We observe small arbitrage gaps, as well as the structural properties our theory predicts from these small gaps: strongly concentrated errors, large shared hard cores, and limited specialization.

---


### 518. [WorldBind: Explicit Correspondence Makes 4D Composition Easy](https://arxiv.org/abs/2612.11686)

**<font color=#1a73e8>作者：</font>** Jiahan Zhang, Shaoteng Liu, Tianyu Wang 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> 4D composition places subjects from image and video references in a shared scene and controls their motion and the camera. Existing methods address these tasks with separate models. We observe that a pretrained video model renders reference appearance well but often struggles to match each region of a guidance video to the correct reference. Building on this observation, we introduce WorldBind, a single model for 4D composition that makes this correspondence explicit. Paired RGB and XYZ inputs make this correspondence explicit: RGB provides appearance, while shared world coordinates encoded as colors link guidance videos to reference images. We train the model on monocular videos alone with cross-time reprojection, which renders each guidance frame from content observed at other frames. This removes the copying shortcut and needs no authored controls or paired editing data. At inference, an LLM agent helps users author the 4D scene in Blender. One model performs six tasks, surpasses specialized methods on camera retargeting and motion editing, and outperforms standard fine-tuning with fewer training iterations. Our project website is this https URL.

---


### 519. [MedNav: Navigating Guideline Graphs for Evidence-Grounded Surgical Procedure Coding](https://arxiv.org/abs/2612.11687)

**<font color=#1a73e8>作者：</font>** Amir Aghdam, Shawn Bonk, Mahdi Alizadeh  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Procedure coding turns each operative note into Current Procedural Terminology (CPT) codes that determine reimbursement and compliance, so every code must follow from documented facts and obey interacting billing rules that change every year. We present MedNav, which grounds large language model (LLM) reasoning in an executable knowledge graph compiled from coding guidelines. The LLM acts as an agent that can only navigate the graph through tools, quoting the note for each fact it records; a deterministic executor selects the codes, enforces every encoded rule, and asks the surgeon a targeted question wherever a deciding fact remains unresolved. A clinical workspace shows coders the navigation path as a reviewable reasoning trace and lets surgeons answer questions with one tap; the graph works with any compatible LLM without fine-tuning. On 1,965 real operative notes from Jefferson Health neurosurgery, with four open-weight models served on-premise, MedNav improves micro-F1 over retrieval augmentation by 3.9 to 25.0 points, reaching 74.6, with no NCCI, add-on, or unit-limit violations, and once an oracle answers its questions from the billed codes, its output includes every billed code for up to 71% of notes. MedNav is open source and planned for deployment at Jefferson Health.

---


### 520. [Parallel Instance Decoding for Language-Guided Localization in Aerial Images](https://arxiv.org/abs/2612.11701)

**<font color=#1a73e8>作者：</font>** Shubham Patle, Muhammad Zaigham Zaheer, Mustansar Fiaz 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Earth observation (EO) localization is challenging due to large scene sizes, complex backgrounds, large variations in object scale and varying numbers of target objects. Existing remote-sensing vision-language models (RSVLMs) typically perform localization tasks, such as grounding, detection, and pointing by autoregressively generating bounding-box coordinates. As the object count increases, this step-by-step decoding becomes slow because boxes are produced one at a time and each prediction relies on earlier ones. To address this limitation, we introduce Parallel Instance Decoding (PID), a unified generative localization framework that separates instance identification from spatial localization. Given a textual reference (a class name or phrase), PID first generates a variable-length set of point addresses, with one address representing each matching object instance. It then predicts the bounding boxes for all identified instances in a single parallel decoding pass. To enable independent box prediction, we use an instance-isolated attention mask that allows each box to attend to the full image and its corresponding address while preventing attention to other boxes. Under the same training data and experimental setup, PID improves F1@0.50 over the direct-box baseline by 8.3 points on DIOR and 7.3 points on the DOTAv2 dataset, with a smaller DOTAv2 gain on test images that overlap little with the training imagery. It also reduces complete-response latency by 22.4% and 43.6%, respectively. Moreover, PID performs favorably well against general-purpose VLMs and specialized RSVLMs on grounding and pointing tasks.

---


### 521. [WorldRender: A Multi-Modal and Multi-Fidelity Dataset for Proxy-Conditioned World Modeling](https://arxiv.org/abs/2612.11702)

**<font color=#1a73e8>作者：</font>** Chaofan Luo, Zihao Yang, Wangbo Yu 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent advances in LLM-based 3D modeling have made it possible to pair agent-built coarse proxies with video diffusion renderers, enabling a hybrid generation paradigm for interactive video world models. Scaling this paradigm requires models to handle diverse proxy types and varying levels of detail while maintaining consistent appearance across long trajectories and repeated visits. However, existing datasets are limited in scale and cover a narrow range of proxy fidelities and modalities, with short trajectories that lack sufficient loop closures for learning long-term consistency. To address these limitations, we introduce WorldRender, a comprehensive dataset for proxy-conditioned world modeling. It pairs RGB videos with colored and white-box proxies at three levels of detail, covering diverse local revisits and long traversals in both first- and third-person views. Each sequence also includes aligned ground-truth depth, normals, optical flow, and material buffers. To improve long-horizon consistency, we also develop a geometry-guided memory mechanism that retrieves complementary historical views as references for subsequent generation. Trained on WorldRender, the resulting model produces high-quality videos and surpasses state-of-the-art closed-source models in revisit consistency. Finally, we introduce a benchmark to evaluate appearance memory across scenes and revisit intervals, enabling systematic comparisons of how well models retain generated content under proxy control.

---


### 522. [WorldGround3D: Any-Prompt Monocular 3D Grounding in the Wild](https://arxiv.org/abs/2612.11709)

**<font color=#1a73e8>作者：</font>** Shihao Wang, Zhiyuan Qi, Xinyu Wei 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Driven by large-scale, multi-domain 3D data, recent monocular 3D detectors generalize across novel categories, scenes, and cameras. However, most only support simple, direct prompts (e.g., category names, points, boxes) to identify targets. Natural requests, by contrast, often specify targets implicitly: they describe objects by appearance and spatial relations, indicate them through intent, or compose multiple constraints that current detectors struggle to handle. To fill this gap, we present WorldGround3D, an any-prompt monocular 3D grounding system in-the-wild: given an image and a free-form language query, we identify all intended objects and predict their metric 3D boxes. To this end, we develop WorldGround3D-Engine to convert 3D detection annotations into referring and reasoning queries with verified target sets, constructing WorldGround3D-1M (over 1M training queries) and WorldGround3D-Bench, a 17K-query human-reviewed benchmark spanning appearance, spatial referring, intent, and compositional reasoning. Finally, we train WorldGround3D, a VLM-based model that interprets visual and language prompts and decodes the complete target set in parallel. WorldGround3D achieves leading results on WorldGround3D-Bench, outperforming the strongest baseline by 11.0 ODS. Notably, it also generalizes to conventional 3D detection: WorldGround3D remains on par with the state-of-the-art WildDet3D on Omni3D, while surpassing it on WildDet3D-Bench and in zero-shot transfer to unseen Argoverse 2 and ScanNet.

---


### 523. [How Should We Scale Visual Generation at Test Time? Depth, Breadth, and Hybrid Strategies](https://arxiv.org/abs/2612.11710)

**<font color=#1a73e8>作者：</font>** Shantanu Jaiswal, Mihir Prabhudesai, Nikash Bhardwaj 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Test-time scaling is increasingly used to improve visual generation, yet it remains unclear how best to select and combine scaling strategies given their tradeoffs in accuracy, latency, throughput, compute cost, and visual quality. We study this question by systematically evaluating test-time strategies including sampler-depth scaling, breadth-oriented parallel sampling, step-by-step construction, iterative refinement, and hybrid breadth-depth policies for compositional text-to-image generation. Our results show that the preferred strategy depends on prompt complexity and cost assumptions: parallel sampling remains competitive for simpler prompts and high-throughput settings, while iterative refinement becomes increasingly useful as prompts require more object, spatial, numeric, and relational bindings. Surprisingly, step-by-step generation does not consistently inherit the benefits of step-by-step reasoning in language models, since early visual decisions about field of view, layout, scale, and resolution can constrain later edits. Across fixed budgets, our proposed hybrid policies often provide the strongest accuracy-cost tradeoff through combinations of exploration, construction, and refinement. With only an 8-step Qwen-Image-2.1-Turbo and Inkling 2 Mini, our best hybrid policy beats GPT-Image-2.6 (flare) in prompt adherence on GenEval2 and T2I-CoReBench, and matches Nano Banana 2 and Pro on the latter, at lower cost per prompt. Finally, we show that refinement-based scaling is bottlenecked by verifier and editor reliability, and that adaptive routing can recover much of the benefit of fixed hybrid policies at lower average cost in a proof-of-concept study on Qwen-Image. Together, our findings provide practical guidance for scaling test-time compute in visual generative models.

---


### 524. [Action Decision Models for Computer Use](https://arxiv.org/abs/2612.11711)

**<font color=#1a73e8>作者：</font>** Zixian Ma, Piotr Teterwak, David An 等 14 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Choosing a plausible action does not guarantee progress toward a computer-use task. We introduce Action Decision Models (ADMs), which learn action preferences reusable for both test-time scaling and actor improvement. A teacher uses privileged lookahead to compare short continuations of competing actions; a student learns these preferences from the current observation and interaction history alone. Across three web benchmarks, ADM-based decisions improve mean task success by over $5\%$ with local browsers and $7.2%\%$ under stealth browsers, including about $10%\%$ on WebVoyager. Qwen3.5-9B SFT with ADM reaches $60.1%\%$ success on OSWorld-Verified. A compact 4M-parameter head matches the 4B decoder's web success with about $40%\%$ fewer system FLOPs. Reusing the preferences for actor learning improves success by $5.7%\%$ through offline preference training and by up to $8\%$ over outcome-only baselines in online RL on Online-Mind2Web.

---


### 525. [Code Any Shape: Feedforward 3D Program Generation from a Single Image](https://arxiv.org/abs/2612.11712)

**<font color=#1a73e8>作者：</font>** Zehan Zheng, Wei Cao, Chenlong Wang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Most 3D shapes are represented as meshes or other dense formats, which are unstructured and difficult to edit. Code offers a compelling alternative: programs express shapes as structured, editable compositions of parametric operations and can be generated autoregressively by leveraging the priors of large language models. However, existing image-to-program methods are either restricted to mechanical CAD models or rely on iterative render-and-compare agents that incur high inference costs. To bridge this gap, we present Code-Any-Shape, a vision-language model that generates image-aligned 3D programs in a single forward pass. Specifically, we introduce GeoFunc, a unified general-purpose geometry language, and construct CAS-600K, a large-scale corpus of 617K image-3D-code triplets spanning 19.8K categories across five domains, alongside the CAS-Bench evaluation benchmark. Trained on this data via supervised fine-tuning and reinforcement learning with hierarchical execution-grounded rewards, Code-Any-Shape demonstrates strong visual-geometric alignment. Extensive experiments show that it surpasses frontier proprietary models in geometric accuracy, matches agent-based methods at roughly 200x lower cost, and achieves state-of-the-art performance on CAS-Bench and three external benchmarks.

---


## ⚠️ 待复核论文

> 以下论文保留内部待复核标记，并统一放在大模型章节末尾。

### 526. [Cost-Aware Benchmarking of Local, Global, and Foundation Models for Time Series Forecasting](https://arxiv.org/abs/2612.08361)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Iman Kohyarnejadfard, Vance Reavie  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Selecting the optimal forecasting model is increasingly complex given the proliferation of local, global, and foundation families. Although different models yield varying levels of accuracy, practitioners must balance this performance against computational cost to select the optimal model for their specific data; yet, few published comparisons evaluate both metrics on datasets entirely unseen during training. We address this gap by benchmarking seventeen such models on a licensed panel of thousands of weekly retail series absent from every pretraining corpus. The evaluation employed a rolling-origin protocol with equal external tuning budgets, paired significance tests, a contamination audit, and compute measured on a single dedicated node. At the four-week horizon, four models were statistically indistinguishable in accuracy: Chronos-2, TimesFM-2.5, AutoARIMA, and N-HiTS. Their costs, however, spanned three orders of magnitude, from 2.3 to 3,404 compute-seconds per 1,000 series. The cheapest of the four, Chronos-2, was also the cheapest of all 17 models, and the most expensive, AutoARIMA, the most expensive of all 17. When accuracy cannot separate the leaders, cost decides. We also scaled the panel from 500 to 4,000 series, scoring every size on the same 500: N-HiTS, the strongest trained global model, gained only about 1% in median per-series accuracy, while its cost per series fell from 103 times below AutoARIMA's to 677. On long, dense panels, model choice is therefore a cost decision, and the error measure must be fixed before the model. The evaluation harness, configurations, and results are publicly released.

---


### 527. [PI-SAE: Aligning Sparse Autoencoders with Shape-Part Concepts for 3D Multimodal Foundation Models](https://arxiv.org/abs/2612.08557)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Jie Ma, Yi Zhu  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Pretrained 3D multimodal foundation models learn rich point-cloud representations, yet their internal representations remain largely opaque. Sparse autoencoders (SAEs) offer a promising approach to concept-level interpretation by decomposing dense representations into sparse latent directions. Although SAEs have been studied in language and 2D vision foundation models, their application to 3D multimodal foundation models remains largely unexplored. For 3D multimodal models, shape-part concepts such as chair back and lamp shade provide a natural basis for interpretation. However, conventional SAEs are discovery-oriented and provide no mechanism for ensuring that predefined shape-part concepts are represented in the SAE latent. In this paper, we introduce the Part-Intervention Sparse Autoencoder (PI-SAE), an intervention-based training framework that encourages SAE to encode a predefined set of shape-part concepts. The core idea of PI-SAE is to remove a target part from a point cloud and encourage the resulting activation change to be captured by a small subset of latent directions, thereby encouraging those directions to encode the corresponding part concept. Experiments show that PI-SAE learns more class-specific latent directions than a conventional reconstruction-only SAE. Human audits further demonstrate that PI-SAE successfully captures the target part concepts, while part-removal experiments provide causal evidence for this alignment. Finally, we show that PI-SAE can be used as a concept bottleneck for interpretable point-cloud classification.

---


### 528. [KQE-FM: a training-free quantum foundation model for reproducible single-cell discovery](https://arxiv.org/abs/2612.08567)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Henry Han  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Single-cell foundation models are pretrained on millions of cells, yet their reproducibility remains largely untested. Here we show that a foundation model for cells need not be trained at scale and should not be judged by accuracy alone. We introduce KQE-FM, a training-free quantum foundation model built from a single exact decomposition of 2,990,000 cells across 13 atlases and paired with an entanglement-free quantum encoding. When run twice on three new atlases, trained models gave inconsistent results: with Universal Cell Embeddings (UCE), 87.5% of brain nuclei lost all 15 of their nearest neighbors. In contrast, KQE-FM produced identical neighbors, clusters and markers, while achieving the highest zero-shot accuracy across all three atlases (adjusted mutual information 0.81 to 0.95). It also outperformed a trained classifier in cell-label transfer, retained its accuracy on a brain atlas using just 5% of sequencing reads, and kept cell types well separated despite outliers.

---


### 529. [Federated Learning vs TabPFN: Does Data Federation Still Add Value for Rare Clinical Outcomes?](https://arxiv.org/abs/2612.08752)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Piter Nicolaas, Naman Goel  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In federated learning, individual sites (such as hospitals) that each hold some data, can collaborate with one another to train a model on the data from all collaborating sites. However, federations may be costly to set up, involve residual privacy risks, and prior work also shows that not all sites may benefit from them. Recent developments in tabular foundation models such as TabPFN promise strong performance on small datasets. These foundation models are pre-trained on a massive number of synthetic datasets, and make predictions using in-context learning on real data examples provided at inference time. In this paper, we ask: to what extent can hospitals using TabPFN on their own data alone achieve the performance that federated classical models would achieve?
We report the results from a systematic empirical study investigating this question. We compare local TabPFN with local and federated classical models (logistic regression and XGBoost) on four clinical datasets. To mimic rare diseases, we artificially reduce disease prevalence to multiple rarity levels. Despite TabPFN's strong performance, we find that it does not match federated learning performance in settings where federation provides significant improvement over local models. In our experiments, TabPFN tends to handle low prevalence better than classical models, but federation becomes increasingly beneficial as positive cases become rarer. These results emphasize that data federations remain important infrastructures to invest in, providing additional data where advanced models alone are not sufficient.

---


### 530. [A Unified Foundation Model for Quantitative Tumor Profiling and Interpretable Biomarker Discovery](https://arxiv.org/abs/2612.08829)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Qian Zeng, Dejia Cai, Junlin Hou 等 26 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Histopathology images capture tissue architecture and cellular organization that reflect tumor biology and clinical outcomes, yet quantifying these patterns at scale remains challenging. Here we present PathMarker, a promptable pathology foundation model pretrained on 3.86 million image--concept pairs by aligning image regions with hierarchical pathology concepts in hyperbolic space. Across 46 datasets, PathMarker outperformed the strongest foundation model baselines by 7.0 and 6.3 percentage points (pp) in mean Dice for tissue and cellular structures, respectively. These gains were particularly pronounced for challenging targets, reaching 20.5 pp for highly irregular tissues, 15.0 pp for small cells and 13.2 pp for densely packed cells. Building on PathMarker, we developed a scalable framework that transforms segmentation results into quantitative tumor profiles for clinical prediction and biomarker discovery. Across 17 clinical cohorts comprising 8,863 patients with breast, colorectal, thyroid and gastric cancers, the framework identified a total of 165 task-specific biomarkers for predicting ER, PR and HER2 status, molecular subtype, pathological stage, mismatch repair status, BRAF mutation status and survival. The resulting biomarker panels predicted overall and disease-free survival in independent external cohorts (C-indices up to 0.76), with individual spatial immune biomarkers also demonstrating high prognostic value. Notably, among patients with stage III colorectal cancer, the association between adjuvant chemotherapy and survival varied with tumor--lymphocyte proximity (interaction $P < 0.01$), with longer survival observed in treated patients with low proximity. These findings establish PathMarker as a foundation for quantitative tumor profiling and systematic biomarker discovery from routine histology.

---


### 531. [SwarmEQA: Multi-UAV Embodied Question Answering](https://arxiv.org/abs/2612.08833)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Maojia Wu, Bairong Zhang, Hangzheng Yu 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multi-UAV embodied question answering (EQA) requires a team to actively gather spatially distributed evidence and provide an answer. However, existing benchmarks remain limited to single-agent, indoor, or passive multi-view settings. To bridge this gap, we introduce SwarmEQA, a simulation-based outdoor benchmark comprising 2,192 manually annotated EQA tasks across 47 AirSim scenes and 13,152 episodes instantiated with teams of 1 to 6 UAVs. Matched task instances across team sizes enable evaluation of answer quality and mission makespan under a shared protocol. We also present SurveyCorps, a centralized baseline that integrates cross-agent context in a fixed-size recurrent memory, predicts joint actions with a Flow-DiT action head, and estimates team-level termination from accumulated evidence. SurveyCorps is trained with SFT followed by GRPO. Experiments show that SurveyCorps outperforms the strongest training-free active baseline in answer accuracy, while scaling from 1 to 6 UAVs significantly reduces the maximum individual trajectory length while retaining competitive accuracy. SwarmEQA and SurveyCorps provide a controlled testbed for studying cross-agent evidence integration and coordinated exploration in outdoor UAV teams.

---


### 532. [What Do Foundation Models Know About Physics?](https://arxiv.org/abs/2612.08881)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Meng Wang, Mingyang Bao, Xiangtai Li 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Foundation models excel at perception and generation, yet which physical information their representations encode, and whether it supports prediction, is unclear. We evaluate pretrained visual, tactile, and audio models with diverse training objectives on object properties, spatial and kinematic states, dynamical factors, and physical events. Frozen-representation probing measures what is recoverable; input controls test which observations support recovery and whether existing readouts transfer; interventions delete or exchange variable-associated components and measure their effect on fixed predictors. Object properties and position are broadly accessible; discriminative and latent-predictive models lead pixel generators, and velocity, especially along the viewing axis, is far harder. Final-frame cues alone support many readouts, and fixed readouts break under temporal, viewpoint, and shape changes, although the information remains recoverable after refitting the readouts. Event judgments favor predictive and generative video models, yet non-penetration stays near chance. Finally, prediction dependence follows a variable's causal role, even through a frozen V-JEPA predictor. Decodability alone is insufficient to explain dependence. Project page: this https URL

---


### 533. [Effective-Weight AdamW for Shared-Input LatentMoE](https://arxiv.org/abs/2612.08963)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Yuehu Gong, Jiashu Hou, Li Wang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Latent mixture-of-experts layers use one down-projection across all routed experts. Applying AdamW to the factors makes the update depend on the latent coordinate system. We adapt LoRA-Pro to the shared input product by projecting the loss gradient jointly, applying Adam in effective-weight coordinates, and jointly fitting the Adam direction with a single update to the shared projection. We give the conditions for invariance to latent basis changes and evaluate the method against factor AdamW under matched pretraining budgets. The mean held-out NLL on the 10.71M-parameter model at 120M tokens is 4.15236 for factor AdamW and 4.12404 for effective-weight AdamW. The three-seed paired difference is -0.02833 nats/token (95% interval [-0.04237,-0.01428]). On four zero-shot commonsense tasks, the equal-weight mean is 30.23% for factor AdamW and 30.32% for effective-weight AdamW, with a paired interval spanning zero. Larger-model evidence consists of same-hardware systems measurements.

---


### 534. [Desi Agent: Code-Labelled Distillation Makes a 3B Model a Safer Multilingual Banking Agent than Its 14B Teacher](https://arxiv.org/abs/2612.09011)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Ritankar Mondal, Kanishk Sagar  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Customers of Indian banks write in Hindi and Bengali, in native script or romanized, and often mix in English; they also often omit the identifier a banking action needs. We fine-tune Tiny Aya Global (3.35B) into a tool-calling support agent for English, Hindi, Bengali, Hinglish and Banglish with AgentTune, using a data recipe in which every gold tool call comes from code and is executed against a mock bank, while a 14B teacher only writes the customer's words and the final reply. On 486 held-out conversations, task success rises from 45.9% to 97.7% and wrong or unrequested account actions fall from 20.8% to 1.8%; the 3B student beats its 14B teacher (67.5%). We then attack our own headline: unseen wording from another model family (91.8%), a bank returning shifted values (97.7%), real BANKING77 customer messages, where we find and close a grounding failure (executed unsafe actions 6.3% -> 0.4% with a guard, 0.0% once grounding examples are in training), and multi-turn language switches, where an audited reward, two rounds of rejection-sampling fine-tuning and online GRPO raise right-action-in-the-right-language from 34.0% to 74.7-78.3% (two GRPO seeds) with no regression. All models, data and evaluation traces are public.

---


### 535. [JELLO: Learning to Loop Diffusion Transformers for Reward Alignment](https://arxiv.org/abs/2612.09015)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Leo Zhu, Abhinav Shrivastava, Anirud Aggarwal  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Diffusion transformers (DiTs) generate images and videos by spending test-time compute on iterative denoising, yet execute each transformer block only once per denoising step. Recent work loops DiT blocks to increase effective depth without adding parameters, but relies on hand-crafted loop schedules at inference or requires training from scratch with fixed loops. Learning to loop a pretrained DiT poses a joint optimization problem: deciding which blocks to repeat, when, and how often, while adapting weights not trained to loop. We introduce JELLO (Jointly Evolving Loops via Lamarckian Optimization), which couples evolutionary search over loop schedules with lightweight adapter training, with offspring inheriting their parents' adapted weights. We use JELLO to align pretrained DiTs with human preference proxies, improving visual quality and reducing artifacts and compositional errors. Across five latent- and pixel-space backbones, JELLO improves preference scores and prompt following; on Scale-RAE DiT-9.8B, it outscores Loop Guidance on DPG-Bench (83.85 vs. 82.55) with 75% less inference compute. JELLO likewise outscores every test-time scaling (TTS) sampler on DPG-Bench with up to 5x less compute on four of five backbones. Learned schedules also compose with reward fine-tuning and test-time scaling, and transfer zero-shot to video generation on PixelUMM, establishing looping as a learnable axis of computation even in DiTs never trained to loop.
Project website: this https URL

---


### 536. [LifeTrail: Benchmarking Multimodal Memory, Personalization, and Proactive Assistance over Long-Horizon Real-World Life Traces](https://arxiv.org/abs/2612.09085)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Zixuan Wang, Dayu Yue, Yilin Gui 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Personal AI assistants must connect a user's everyday experience with their preferences, evolving circumstances, and immediate needs. Existing benchmarks evaluate personalized assistants on chat histories, synthetic profiles, or short recordings rather than on months of real-world experience. We collect LifeAtlas, a dataset of more than 180k multimodal life records, including photos, audio transcripts, locations, and assistant chats, from more than 150 users over up to three months. On top of it, we build LifeTrail, a benchmark of over 1,300 multiple-choice questions spanning 16 tasks in four capabilities: personalization, memory, proactive assistance, and multimodal grounding. An agentic pipeline expands human-written seed questions into grounded questions, and every benchmark question passes cross-model validation and human review. We evaluate memory systems and retrieval methods with three answer models. Memory systems that consolidate the history perform best, yet every setting remains at least 15 points below gold evidence, which makes retrieving the relevant records the main bottleneck of personal agent systems. Agentic RAG improves factual recall over reranked multimodal RAG but lowers accuracy on personalization and updated facts. Proactive inference remains difficult even with gold evidence, and higher reasoning effort brings the largest gains on these questions. We further benchmark 22 frontier models on the challenging LifeTrail-Hard under varying reasoning effort and tool budgets. The strongest model reaches 74% accuracy, and higher reasoning effort helps more than a larger tool budget.

---


### 537. [Auditing Privacy Leakage in Tabular Foundation Model Embeddings](https://arxiv.org/abs/2612.09163)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Xun Wang, Adam Dziedzic, Michael Backes 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Tabular Foundation Models (TabFMs) produce context-aware embeddings that are increasingly stored, shared, and reused for retrieval, clustering, and cross-institutional data exchange. These embeddings are often treated as privacy-preserving substitutes for raw tabular records, yet their attribute-level information content remains poorly understood. We present a systematic privacy audit of TabFM embeddings: given an embedding and varying amounts of side information, how accurately can sensitive attributes be recovered? We introduce Cascade Probing, a sequential probing method that measures recoverability while accounting for inter-attribute dependencies, significantly outperforming joint probing and optimization-based inversion baselines. Across four TabFMs (TabPFN, TabDPT, Mitra, TabICL) and ten datasets, we find that even without any side information, 65--95% of sensitive attributes can be recovered from embeddings alone. More critically, recoverability exhibits a Privacy Cliff: revealing a single known attribute sharply increases the recoverability of all remaining attributes. This phenomenon generalizes across model architectures and diverse domains, and is not eliminated by standard embedding transformations including noise injection, PCA, and knowledge distillation. These findings suggest that we need more formal privacy techniques for protecting sensitive information inside TabFM embeddings. Our code is available at this https URL.

---


### 538. [An EHR foundation model for clinical decision-making in intensive care](https://arxiv.org/abs/2612.09222)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Xiao Yang, Xuejiao Zhao, Zhiqi Shen  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Foundation models pretrained on large-scale electronic health records (EHRs) can leverage patients' medical histories to support a wide range of clinical decisions. However, many existing EHR foundation models are designed for sparse longitudinal records and are poorly suited to modelling the densely recorded clinical events and rapidly evolving patient conditions in intensive care. Here we present DeepEHR, a longitudinal intensive care foundation model pretrained through self-supervised learning on HarmoICU. This harmonised dataset comprises 420,830 intensive care stays and more than 348 million clinical events from eight publicly available databases. DeepEHR employs a dual-branch architecture that groups clinical events by event type and time window, respectively. The event-type branch captures individual event-type trajectories and relationships across event types, while the time-window branch characterises short-term clinical states and their longitudinal evolution. DeepEHR achieves the strongest overall performance across 47 clinical tasks spanning clinical outcome prediction, disease phenotyping and clinical intervention prediction. These findings establish DeepEHR as a foundation model for intensive care with broad potential for clinical decision support.

---


### 539. [Ask Twice, Search Once: Semantic Query Augmentation with a Weighted Retriever](https://arxiv.org/abs/2612.09303)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Mark Athugodage, Dmitry Ilvovsky  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Retrieval quality is often limited by the query itself: a single user query rarely matches the phrasing of relevant documents in the target collection. Multi-query augmentation methods address this by generating several rewrites, but they run a separate search for each rewrite. In this paper, we introduce SemaRAG, a technique that enriches queries with explicit semantic signals before retrieval. We explore two complementary augmentation strategies: frame identification, i.e., producing a structured semantic frame (an event type with its description and roles), and paraphrasing. The core of SemaRAG is a Weighted Retriever that performs a single, unified search over a pre-clustered index, combining the original query with its augmented counterpart without the latency of multiple retrieval passes. Evaluated on multiple benchmarks in English, Japanese, French, and Russian, SemaRAG outperforms the dense retriever baseline in most cases and achieves competitive results against DMQR-RAG, RAG-Fusion, HyDE, and Agentic RAG. Among the two strategies, paraphrasing offers the best trade-off between latency and retrieval quality. An ablation of adaptive fusion shows that an additional consistency term is redundant: it has no effect on ranking when the query and its augmentation are weighted equally and helps only when the query weight is suboptimal, leaving the query weight as the single parameter to tune. We further show that the Weighted Retriever can improve in quality under cluster pruning (i.e., probing only a fraction of the index) while substantially reducing search time. Our results demonstrate that principled semantic augmentation can be both efficient and robust across languages and domains.

---


### 540. [FedIDEALS: Federated Inferred-Domain Expert Routing with Branch-Specific Adaptive Layer-Wise Scaling](https://arxiv.org/abs/2612.09461)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Yiyun Luo, Xiaoyu Ren, Zeshen Li 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Data heterogeneity is a well-known challenge in federated learning, producing client drift. Clustered mixture-of-experts (MoE) separates coarse-grained inter-domain variation, yet it still applies a uniform step size to every client and layer, overlooking layer-wise reliability differences. Therefore, we propose FedIDEALS (Federated Inferred-Domain Expert Routing with Adaptive Layer-Wise Scaling), which keeps an independent per-cluster, per-branch controller combining a cluster-level reliability factor with a client-specific conflict factor to rescale per-layer learning rates. Our analysis isolates scaled client-drift terms in a conditional convergence bound, which can be tightened without additional communication rounds. Experiments on four image benchmarks show that FedIDEALS consistently improves accuracy and generally reduces across-seed variation relative to the federated MoE baseline under label-distribution skew and client-level label-noise heterogeneity. Overall, our work provides theoretical and empirical evidence that branch-specific, layer-wise adaptation is inherently well-suited to intra-cluster heterogeneity.

---


### 541. [Fuxi: Conflict-Aware Tri-Level Coordination for Unified Multimodal Understanding and Generation](https://arxiv.org/abs/2612.09674)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Yatai Ji, Shanlin Sun, Tian Xie 等 16 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Unified multimodal models aim to understand, generate, and edit visual content within a single network, so that the same visual knowledge can support perception, reasoning, and synthesis. In practice, however, understanding and generation place different demands on a shared backbone: understanding emphasizes high-level semantics, whereas generation requires fine-grained spatial detail. In our gradient analysis, the two tasks show little conflict in their optimization directions, as their gradients remain nearly orthogonal. The conflict lies instead in their competing demands on the shared network: the two tasks prefer different depths and compete for the same feed-forward capacity. Based on these observations, we present Fuxi, a unified model that coordinates the two tasks at three levels, keeping a shared backbone while giving understanding and generation tokens their own pathways. At the depth level, Role-Queried Attention Residuals let understanding and generation tokens adaptively fuse features from different depths for their respective functions. At the width level, Role-Pooled Mixture-of-Experts provide separate understanding and generation expert pools to allocate capacity to each task. At the representation level, an End-to-End Unified VAE trains the autoencoder inside the model, so that a single latent space shaped by understanding and reconstruction serves every task. With one backbone and shared visual representations, Fuxi handles image understanding, generation, and editing; each of the three modules improves both understanding and generation, and the full model achieves strong performance across a wide range of understanding and generation benchmarks.

---


### 542. [Janus-Talker: Dual-Route Affective-Cognitive Empathy Understanding for Conversational Speech Synthesis](https://arxiv.org/abs/2612.09697)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Zhenqi Jia, Yuan Zhao, Yifan Hu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Conversational Speech Synthesis (CSS) aims to generate natural and empathic speech in user-agent interactions. Existing empathic CSS methods usually directly predict the target emotion from dialogue context or further introduce explainable contextual reasoning, such as chain-of-thought and theory-of-mind, to improve empathic understanding. However, the neurobiological dual-route theory of empathy suggests that empathy involves complementary coordination between rapid affective empathy and deliberative cognitive empathy, rather than a single empathic judgment. Without such coordination, models struggle to reconcile surface affective cues with deeper psychological needs, leading to a mismatch between the empathy conveyed by the generated speech and the user's actual needs. To address these issues, we propose Janus-Talker, an empathic CSS framework with affective-cognitive empathy coordination. Specifically, Rapid Affective Empathy Perception understands affective change in the context to infer the immediate affective response required by the target utterance. Deliberative Cognitive Empathy Reasoning reasons step by step about the causes of the user's affective change and the underlying psychological needs, thereby determining the empathic response stance that the agent should take. Affective-Cognitive Empathy Coordination assesses the consistency between affective empathy and cognitive empathy, performs complementary discussion or conflict debate, and generates a reconciled empathic expression description. Finally, EmoGRPO-based Speech Generation optimizes candidate speech generation with speech-quality and affective rewards, improving emotional expression while ensuring speech quality. Extensive experiments demonstrate that Janus-Talker achieves strong performance in both speech quality and emotional expression compared with advanced baselines.

---


### 543. [When Evidence Metrics Disagree? Controlled Evaluation of Budgeted Multi-Hop Question Answering](https://arxiv.org/abs/2612.09880)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Cheng Shen, Tianyi Zhou, Aniri 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> A multi-hop question answering system can retrieve the right article yet omit the passage that supports the answer. Under a tight evidence budget, therefore, an article hit alone tells us little about what the reader actually saw or how it responded. To address this gap, we introduce the Controlled Evidence Allocation Evaluation Protocol (CEAP), which binds annotations to source occurrences, checks the token count of the complete evidence shown to the reader, and measures how answers change when one stage of the pipeline is varied. For systems that propose several contexts, CEAP further computes the expected best answer score over a shared anchor and alternatives matched in number and length. We demonstrate CEAP through controlled comparisons on three benchmarks. On HotpotQA, for example, changing the definition of a match shifted measured coverage even when predictions were held fixed. On the MultiHop-RAG news release, sparse window selection within shared articles gained 2.52 F1 points over dense selection at a 192-token cap, but restricting both rankers to equal-length candidate windows on the same questions reduced that gap by 2.90 points, leaving its direction unresolved. Finally, on MuSiQue, matching candidate counts and lengths largely removed the best-case advantage of an expanded proposal family. Together, these results show that CEAP makes each conclusion traceable to the evidence, the input change, and the alternatives that support it.

---


### 544. [Source Motion Forcing for Trajectory-Consistent Causal Video Generation](https://arxiv.org/abs/2612.10325)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Kai Wu, Lesi Wei, Xinji Tan 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Block-causal autoregressive (AR) video diffusion is widely adopted for streaming generation and world modeling because it pairs parallel teacher-forcing flow matching (FM) during training with key-value (KV) caching at inference. However, FM supervises denoising only at noisy future destinations, propagating gradients to clean historical object tokens solely through cross-chunk attention and leaving the source states that write the KV cache without direct motion supervision. Analyzing cached representations shows that future displacement emerges in intermediate clean-history states upstream of KV routing. We therefore propose Source Motion Forcing (SMF), which attaches a lightweight, training-only head to directly regress next-chunk 2D displacements from intermediate clean-history object tokens, overcoming indirect cross-chunk credit assignment with zero inference overhead. On pretrained Wan2.1, SMF accelerates convergence to match 70-epoch FM by epoch 50, raises five-epoch parabolic test accuracy from 37.99% to 48.32% (reducing latent prediction MSE by 24.8%), and lowers rollout trajectory error in 3D billiards over FM and geometry attention distillation across multi-seed evaluations.

---


### 545. [SemWM: Data-Efficient Streaming World Models with Semantic Action Priors](https://arxiv.org/abs/2612.10366)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Yuyao Li, Ziyang Zhang, Yubin Jing 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Building interactive streaming world models typically requires large-scale action-labeled data and dedicated control branches trained from scratch. Meanwhile, converting an offline model to a few-step streaming generator under lightweight fine-tuning easily degrades model performance. We present SemWM, which builds first-person and third-person four-step streaming world models on the frozen MiniMax-H3 backbone with roughly 10K labeled clips each. To better use the pretrained text-following prior, we initialize a learnable semantic action bank from motion-descriptive sentences and optimize it jointly with attention LoRA during offline training. We introduce full-clip block-wise causal attention, a sliding-window KV cache, and a first-chunk attention sink in stages to prevent simultaneous changes in causal direction and history truncation from degrading control. We then apply online causal consistency distillation and autoregressive distribution matching distillation to obtain a four-step streaming generator. Action-control and VBench evaluations on held-out test sets show that both models achieve reliable action following, smooth switching, and consistent visual quality at four denoising steps. Ablations confirm that semantic initialization and joint updates are essential for data-efficient control. Under the same training budget, staged streaming adaptation outperforms direct sliding-window training on both interactive control and visual quality. These results suggest that language-guided action conditioning and staged streaming adaptation can effectively turn pretrained video models into streaming world models under low data and parameter budgets. Project page, code, and model weights are available at this https URL.

---


### 546. [EVFGen: Enhancing E-commerce Visual Effects in Video Generation via Reinforcement Learning](https://arxiv.org/abs/2612.10496)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Run Ling, Jing Wang, Jian Lu 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent advances in video generation have achieved remarkable visual fidelity in open-domain scenarios. However, e-commerce visual effects (EVF) videos introduce commercial constraints beyond visual realism, requiring persistent product identity, stable text rendering, and coherent yet persuasive motion design. These constraints reveal a mismatch between reconstruction-based training objectives and the multi-dimensional requirements of EVF videos, which cannot be fully addressed by supervised fine-tuning alone. We present EVFGen, a reinforcement learning framework for enhancing e-commerce visual effects in video generation. The key idea is to model commercial video quality through a set of human-aligned reward components. Specifically, we introduce three complementary rewards: $\textit{Identity Consistency Score}$ to quantify temporal product fidelity, $\textit{Visual Text Score}$ to measure text accuracy and stability, and $\textit{Creativity Coherence Score}$ to evaluate visual narrative evolution under commercial constraints. These reward components jointly characterize the core dimensions of EVF and provide direct optimization signals without training an additional reward model. We integrate them into a Group Relative Policy Optimization (GRPO) framework, enabling stable and scalable policy updates for diffusion-based video models. Extensive experiments show that EVFGen improves product consistency, text stability, and creative coherence while preserving general visual quality. Human studies further validate the alignment between the proposed rewards and user preferences, demonstrating the effectiveness of reward-driven optimization for real-world e-commerce video generation.

---


### 547. [Do Pathology Foundation Models Survive the Smartphone? A Paired Evaluation of Nine Encoders on Microscope-Eyepiece Photographs](https://arxiv.org/abs/2612.10541)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Hasnat Zafar, Ali Zafar  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Pathology foundation models are trained and evaluated almost entirely on whole-slide scanner images, yet scanners are unaffordable for many low-resource laboratories, where a smartphone photograph taken through the microscope eyepiece is a low-cost alternative. Whether current foundation models remain reliable on such images is unknown. We present, to our knowledge, the first paired evaluation of pathology foundation models on smartphone-through-eyepiece photographs, using PLISM-sm, a public dataset in which the same tissue locations were imaged by seven whole-slide scanners and six smartphones under 13 staining conditions. Across seven pathology and two general-purpose frozen encoders and 57,902 registered tiles, linear probes trained on scanner tiles lost 1.7-18.2 points of balanced accuracy on phone photographs with the pathology encoders (22.5 for an ImageNet baseline). In a stricter within-stain analysis that keeps overlapping fields out of training, UNI2-h reached 79.5% scanner and 77.1% phone balanced accuracy on held-out tiles whose tissue type was represented in training, the smallest loss among the nine encoders (2.4 points, 95% CI 1.0-3.6), whereas UNI best retrieved the matching scanner field (96.7% top-1 within the same stain). Across the six phones, lower relative sharpness tended to accompany larger losses (Spearman rho = -0.83, exact p = 0.058). Feature centring, CORAL and few-shot adaptation helped weak encoders, but across three matched splits unadapted UNI2-h exceeded 10-shot H-optimus-0 by 0.3-1.3 points in phone balanced accuracy; one of three paired confidence intervals included zero. Encoder choice for smartphone pathology should therefore be evaluated separately for tissue classification and field retrieval. Code and results are released at this https URL

---


### 548. [How to Train Your Swarm: Counterfactual Credit for Scalable Communication](https://arxiv.org/abs/2612.10834)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Xuefei Julie Wang, Yisong Yue  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Agent swarms have demonstrated the ability to scale intelligence through parallel computation. In many systems, collaboration emerges from prompting or orchestrator training, and agents are rarely trained to communicate. We ask how much more effective swarms become when agents are post-trained to do so. To this end, we formulate counterfactual message rewards (CMRs) that credit agents for helping others achieve higher task rewards. By exploiting the conditional independence of messages within each communication round, we show that a broad family of CMRs induces the same expected message policy gradient. This insight leads to Counterfactual Message Optimization (CoMO), which estimates this gradient using the rollouts already sampled by standard approaches such as GRPO. We find that communication skills learned in small decentralized swarms transfer far beyond the training setting. A 27B model post-trained in swarms of just 4 agents generalizes zero-shot to inputs of up to 4 million tokens and to 512-agent swarms; on an unseen 4M-token reasoning task, it outperforms the strongest baseline by 13 points. The same model also improves orchestrated swarms zero-shot, yielding 4x the gains of orchestrator post-training on a distributed aggregation task. Our findings suggest that communication is a general capability that standard post-training leaves underdeveloped, and that post-training it directly benefits swarms well beyond the setting in which it was learned.

---


### 549. [DejaVuBench: Do Agents Learn from Experience over Ultra-Long Horizons?](https://arxiv.org/abs/2612.10884)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Dongyang Fan, Alex Gronskiy, JP Vasseur 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We present a large-scale study of agentic memory on $\textbf{DejaVuBench}$, our new benchmark of six ultra-long-horizon task suites spanning data science, financial and API workflows, operational ticketing, algorithmic optimization, and software engineering. We evaluate two forms of experience transfer: $\textbf{continual learning}$ across streams of related tasks that process 6--35M new tokens per run (far exceeding a 1M-token context window), with mid-stream policy changes and irrelevant interruptions; and $\textbf{self-improvement}$ through repeated attempts at the same task. We compare in-context learning against external memory systems across nine frontier and open-weight models. Our findings are sobering. $\textbf{The memory mechanisms that we evaluated are unreliable for long-running task streams}$: success rates vary widely across seeds, as differences in retained lessons lead to persistent performance gaps across runs. External memory reduces exploration cost but does not consistently improve task success. And $\textbf{memory-based self-improvement is not guaranteed}$: retaining experience does not consistently outperform independent sampling, and its benefits depend on model capability and on the detail and frequency of verifier feedback.

---


### 550. [MIRROR: Motion-Internalized Reasoning with Reciprocal On-Policy Reinforcement for Unified Motion Generation and Understanding](https://arxiv.org/abs/2612.11000)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Wenhao Shen, Hao Wang, Nanjie Yao 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Unified motion generation and understanding models jointly address text-to-motion generation and motion-to-text understanding. However, existing methods rely on explicit textual Chain-of-Thought (CoT) reasoning and task-specific reinforcement learning. Explicit CoT overlooks fine-grained kinematics and adds autoregressive overhead, while independent rewards limit cross-task feedback. We propose MIRROR, combining Motion-Internalized Reasoning (MIR) and Reciprocal On-Policy Reinforcement (ROR). MIR learns semantic and kinematic latent reasoning states that implicitly encode textual reasoning and phase-wise motion signatures, enabling reasoning entirely during prompt prefill. ROR couples both tasks through reciprocal on-policy cycles, allowing generation and understanding to improve each other during training. Extensive experiments show that MIRROR achieves state-of-the-art performance among unified models in both motion generation and understanding.

---


> [!TIP]
> 当前位于：**501-550**（第 11/12 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | **501-550** | [551-558](./part-12.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
