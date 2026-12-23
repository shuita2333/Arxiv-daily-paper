# 🧠 大模型相关研究 | 2026年12月24日

> 本类共 **261** 篇论文：已确认 **241** 篇，待复核 **20** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**1-50**（第 1/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：**1-50** | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-261](./part-06.md)

---

### 1. [CSForge: Towards Autonomous Construction of Verifiable Environments for Computer Science Research Agents](https://arxiv.org/abs/2612.35575)

**<font color=#1a73e8>作者：</font>** Shumin Wang, Yuexiang Xie, Xiaomeng Chu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> LLM-based agents are increasingly being developed for end-to-end computer science research (CSR), with further progress depending on reliable environments that can be constructed at scale to support their evaluation and improvement. Existing studies provide essential resources for evaluating research agents, but converting these resources into executable tasks remains challenging, as research objectives, experimental constraints, and evaluation protocols should be made explicit. We introduce CSForge, an automated pipeline that transforms published research papers and their released artifacts into verifiable CSR environments through three stages: paper filtering, task synthesis, and environment deployment. Drawing on human research experience, CSForge formulates structured research tasks and refines their evaluation protocols through iterative attack-and-repair to address shortcut solutions. It then reproduces reference experiments and constructs executable environments, checking their consistency with the source artifacts, reported findings, and repeated runs. Across sampled filter-passing papers from seven CS subfields, 86.8% of construction attempts yield executable environments, and 80.0% yield environments that pass human quality review. Experiments with six frontier models show that, even with access to baseline methods and executable environments, current agents struggle to consistently match or improve upon baseline performance. These findings highlight persistent limitations in research-agent performance across real research tasks and point to opportunities for further improvement. We would like to publicly release the complete CSForge pipeline and the resulting environment dataset to support further research.

---


### 2. [Language-model agents trained on expert analyses reconstruct coherent X-ray diffraction data](https://arxiv.org/abs/2612.35577)

**<font color=#1a73e8>作者：</font>** David Simonne, Ewen Bellec, Vincent Favre-Nicolin 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Coherent X-ray diffraction imaging techniques map strain inside crystals with nanometer spatial resolution, but analyses rely on expert-guided non-convex phase retrieval procedures, where each dataset requires careful tuning of algorithm chains and candidate solutions. Here we show that training supplies judgement to language-model agents, reaching expert results via skills, robust procedures distilled from supervised analyses. Trained at the ESRF beamline ID01, an agent reconstructs complete coherent diffraction imaging datasets, where the expert's own sequence of algorithms without per-scan decisions solved only a quarter of the strained scans. A fresh agent given only the skills repeated the analysis from scratch and, on the scans it solved, matched the expert's fine-tuned results nearly as closely as the trained agent, with 14.6 GPU-hours against 112 for the whole training analysis. The agent now runs for the beamline's users, and their feedback extends its skills.

---


### 3. [Artificial Intelligence in Wargaming and the Future of Operational Planning](https://arxiv.org/abs/2612.35591)

**<font color=#1a73e8>作者：</font>** Timothy Wong  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> The automation of course of action development is well advanced. The automation of the wargame that tests those options against a thinking enemy is less discussed, and this article argues that it is the more consequential half, because of the recent advances the intelligent adversary is the one that matters most to a planner today. A language model can take in doctrine, intelligence reporting and commander's intent as plain text, then act within a wargame as an opposing force whose behaviour reflects the doctrinal character of the force it has read, with each move linked to the clause the model cites. Two further advances make this practical. Geospatial reasoning grounds a plan in real terrain rather than an abstract grid, and a two-level command structure lets a senior commander set the intent while junior commanders plan for individual units. The article reviews these developments, identifies the operational weaknesses that benchmarking exposes, and uses an internal testbed to show how doctrinal input shapes the AI commander that emerges. Nothing above platoon level has been run.

---


### 4. [MiniSkydive: Exploring Open-Source Full-Duplex Agents for Real-Time Computer Use and Interaction](https://arxiv.org/abs/2612.35593)

**<font color=#1a73e8>作者：</font>** Chang Nie, Xiaoyu Liu, Yuhao Ji 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Computer-use agents (CUAs) are moving toward real-time human-AI desktop collaboration. However, existing open-source CUAs remain turn-based and rely on heavyweight reasoning, failing to meet real-time requirements, whereas emerging full-duplex multimodal models (e.g., MiniCPM-o 4.5) are designed primarily for spoken dialogue and fall short on desktop tasks. This paper presents MiniSkydive, a training-free full-duplex agent for real-time computer use and interaction. MiniSkydive is based on three core designs. First, we decouple continuous audio-visual perception from action execution, allowing the agent to act proactively as the user speaks and respond immediately to interruptions. Second, we unify fast execution (System 1) and slow reasoning (System 2) over a shared context, combining low-latency GUI control with on-demand deliberate planning. Third, we pair a compact rolling context with on-demand recall of raw interaction history, bounding context length without losing memory details. Coupling these designs enables responsive desktop collaboration and reliable long-horizon computer use. We conduct experiments to validate the effectiveness of MiniSkydive. On desktop tasks, MiniSkydive matches deliberative CUAs on OSWorld-Verified with 18.4% fewer steps while surpassing the real-time CUA Freefall by 28.1%. On our controlled real-time benchmark Skydive-Arena, we reveal a clear gap between current open-source agents and closed-source Skydive, yet MiniSkydive still surpasses the real-time CUA Open-Skydive by 22.6% in normalized score. For streaming interaction on OmniInteract, it outperforms all full-duplex and omni-modal baselines (e.g., Gemini 2.5 Flash Live and MiniCPM-o 4.5) by at least 12.9% in Global IA-QTF1, delivering a more responsive and reliable user experience.

---


### 5. [The Pixel Tax for Vision-Language Models](https://arxiv.org/abs/2612.35654)

**<font color=#1a73e8>作者：</font>** Xujun Che, Rajatsubhra Chakraborty, Ritabrata Chakraborty 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language models can read text from pixels, and rendering text as images is now used both to compress long contexts and to sidestep tokenizers that charge some languages more than others. But what does it cost a model to read a given script? We price each language at its legibility size, the font size at which the model reaches 90% of the accuracy it can attain, measured with psychometric curves for four models and 30 language variants in 21 scripts. Priced this way, pixels are far more unequal than they look at a fixed font size: for the models whose cost grows with page area, inequality across languages grows 2.6-3.3-fold, and almost every script that seems cheaper than English becomes more expensive. The size a script needs is not set by how complex its glyphs are. It is set by how much of the script the model has seen: a few hundred rendered pages make an unreadable script legible, and adapting the vision encoder alone does almost as much as adapting the whole model. An ideal reader that knows the glyphs but no words reads every script at 3.7 pixels per em or less, while the models need 6 to 29. The same curves tell us how to pay less. Three small probes per language read nearly as many languages well as one safe size for all, with a third to half of its tokens, and a forgetting schedule that shrinks personal data faster than the text around it erases phone numbers in every script we tested. For these models, legibility is learned, not seen.

---


### 6. [What the Weights Say and What the Model Knows](https://arxiv.org/abs/2612.35664)

**<font color=#1a73e8>作者：</font>** Roy Abel, Shimon Ullman  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> A hypernetwork can compile a document into a low-rank adapter on a frozen language model. We measure what that adapter stores, in the weights and in the answers, on the same controlled documents. Cosine similarity in the adapter ranks a one-fact edit as closer to the original than a paraphrase of the same facts. The probability that the paraphrase is closer is 0.000 for a shared-basis core and for the official Doc-to-LoRA checkpoint, against 0.133 for a sentence embedding. The same comparison on answer distributions reverses. A paraphrase is closer than a one-fact edit with probability 0.999 for the core and 1.000 for Doc-to-LoRA. Changing one attribute switches that answer and leaves the other answers in place. Changing the template, or the entity's name, does not. The installed function supports question answering and captures about half the gain of placing the document in the prompt. The core, which stores 180 times fewer numbers per document, does not improve on Doc-to-LoRA outside the training distribution, and summing adapters remains far below in-context reading. Amortized document adapters are a wording space that implements an attribute-value memory.

---


### 7. [CoPack-Agents: Zero-Swap Memory Reclamation and Phase-Aware KV Scheduling for Co-Located AI Agents](https://arxiv.org/abs/2612.35695)

**<font color=#1a73e8>作者：</font>** Avinash Patnala, Sai Srinivas Somarouthu, Reetu Singh  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Running dozens or hundreds of stateful AI agents alongside a local open-weights LLM on a single tight-RAM Linux host exposes three concrete bottlenecks in stock Linux and stock vLLM 0.35.0. First, Linux swap keeps idle microVMs alive as host processes; inside a strict 5.0 GiB cgroup v2 cap, even 32 GiB of NVMe swap hits OOM at N=905 calibrated VMs. Second, vLLM's LRU offload policy ignores agent lifecycle state. Third, vLLM's static priority queue never re-ages waiting requests, allowing continuous streams of short turns to starve long-context Turn-0 agents. We present CoPack-Agents (v0.0.1), an open-source Linux prototype that coordinates zero-swap sandbox reclamation, tiered KV eviction, request scheduling, and shared NVMe I/O. Under memory pressure, CoPack-Agents merges only dirty 4 KiB guest pages into a sparse NVMe delta file and exits the idle VM process completely. A quantized ETA eviction policy (auto_belady) uses observed queue-wait and tool-duration EWMAs, while Virtual Finish Time (VFT) deadlines bound arrival cut-in. Because GCP L4 instances lack nested /dev/kvm, we evaluate Firecracker KVM density and live NVIDIA L4 GPU co-location on separate GCP hosts. CoPack-Agents packs 1,024/1,024 calibrated C microVMs and 512/512 Python 3.14 microVMs in 5.0 GiB RAM with zero OOMs and zero swap. On live vLLM 0.35.0, auto_belady+Pri reduces makespan by 5.9% and median TTFT by 17.1% vs. same-priority ARC+Pri. On a randomized mixed coding fleet at N=48, the combined CoPack-Agents scheduler improves makespan by 13.2% and NVMe reads by 28.3% over LRU+FCFS, trading slower cold Complex Turn-0 (67.1 vs. 33.1 s) for faster warm turns (9.19 vs. 11.5 s). At N=96, VFT completes 96/96 agents with zero timeouts while revealing a structural limit: because stock vLLM pins its 3.0 GiB CPU KV buffer statically at startup, KV hits drop to 28.7% once live KV reaches about 15 GiB.

---


### 8. [Tools Inside-Out: Improving Post-Training of Large Language Models for Function Calling](https://arxiv.org/abs/2612.35696)

**<font color=#1a73e8>作者：</font>** Kaisheng Liang  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Function calling is a core capability of large language model (LLM) agents, enabling them to interact with external tools. A key challenge is deciding whether any available tool can fulfill the user request, especially when a tool looks relevant but cannot fulfill it. We investigate post-training for direct function calling and find that supervised fine-tuning (SFT) substantially improves accuracy, with limited further gains from DPO or GRPO. After SFT, the model may still call a tool that looks relevant but cannot fulfill the request. We propose Tools Inside-Out (TIO), a two-stage post-training framework that selects examples from the existing training data through Reason-Filtered Replay and adds new refusal examples through Hard-Negative Refusals. To reinforce correct tool use, we prompt the model to reason through training requests, and we replay only the call outputs from correct responses. To reduce erroneous calls, we replace usable tools with look-alikes that cannot fulfill the same requests and train the model to make no call. Experiments on Llama and Qwen models show that TIO improves single-turn accuracy on BFCL under both LoRA and full-parameter fine-tuning. For example, on Llama-3.2-3B-Instruct, our two-stage training improves accuracy from 62.6% on the original model to 75.0%, the highest score among the methods compared.

---


### 9. [RT-Glance: Context-Aware Adaptive Reasoning for Driving VLAs](https://arxiv.org/abs/2612.35707)

**<font color=#1a73e8>作者：</font>** Bimal Thapa Magar, Dawei Chen, Yingcong Li 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language-action (VLA) models offer a promising paradigm for autonomous driving, but their high inference latency hinders real-time deployment on edge devices. A 10 Hz planner allows 100 ms per step, yet Alpamayo-R1 takes 172 ms on an H100 GPU even with FlashDrive, a state-of-the-art acceleration pipeline. Existing driving VLAs perform context-agnostic computation, processing all camera views at every step regardless of relevance. Our key insight is that the amount and spatial distribution of visual information needed for accurate planning vary across driving contexts, creating an opportunity for inference optimization.
We present RT-Glance, a lightweight framework that adapts VLA reasoning computation to driving context. Unlike existing acceleration techniques, RT-Glance determines where computation is needed before processing new frames. It projects a corridor along the model's previous trajectory into each camera, encodes only cameras that see it, and refreshes tokens ranked highest by a learned scorer. Other tokens retain their previous representations, allowing the model to maintain a view of the whole scene. To prevent incorrect plans from persisting without correction, RT-Glance bounds every token's age and refreshes the whole scene at low speed. We evaluate RT-Glance on three Alpamayo models (2B to 10B parameters) across server and edge GPUs. On an H100, it runs Alpamayo-R1 and Alpamayo 1.5 in about 81 ms per step, meeting the 100 ms deadline in 99% of steps. This is a 2.1x speedup over FlashDrive without accuracy degradation on either model. On a Jetson AGX Thor, it accelerates Alpamayo 2 Edge by 2.7x with no accuracy loss. These results show that driving context provides a new, complementary dimension for VLA inference optimization, improving the latency-accuracy trade-off for real-time deployment on resource-constrained edge devices.

---


### 10. [Three-Arm Evaluation of the CliniAtlas Agentic Harness on the Full 525-Case HealthBench Professional Benchmark](https://arxiv.org/abs/2612.35713)

**<font color=#1a73e8>作者：</font>** Josip Vrdoljak, Ivan Luksic, Domjan Baric  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Structured clinical harnesses are a promising way to improve large language model reliability in medicine, as standalone completions frequently omit safety boundaries, accept flawed premises, or lack verifiable citations. We evaluated the nested three-arm progression of the CliniAtlas agentic harness across all 525 HealthBench Professional cases and four model backbones (DeepSeek V4.1 Flash, Gemini 3.8 Flash, Qwen4-35B-A3B, and Inkling-2-Mini). Each model ran as a standalone Base Model (Alone), with the foundational Harness Policy Layer (Rules), and within the Full CliniAtlas Harness (Pipeline), which adds adaptive routing, live multi-source medical retrieval, conditional structured review, and citation validation. All 525 cases were graded once per arm using Amazon Bedrock Claude Sonnet 5.5 (low reasoning), with a random 20% sample ($n = 105$) independently re-graded by GPT-5.4. Pooled length-adjusted scores increased monotonically from 45.0% (Alone) to 57.6% (Rules; $+12.7$ percentage points [pp], $p < 0.0001$) and 60.7% (Pipeline; $+3.0$ pp over Rules, $p = 0.0127$; $+15.7$ pp cumulative, $p < 0.0001$), with 75% of the total gain driven by raw clinical criteria. Moreover, Rules dominated clinical writing ($+27.7$ pp) and red-teaming ($+24.2$ pp), whereas Pipeline drove the largest incremental lift in medical research ($+9.8$ pp over Rules). Cumulative gains persisted on untouched cases ($n = 205$; $+13.8$ pp, $p < 0.0001$) and under GPT-5.4 ($+14.5$ pp; $\kappa = 0.86$), while Pipeline minus Rules attenuated on untouched subsets ($+1.6$ pp, $p = 0.3205$). Operationally, Pipeline lifted inline citations to 79.2%-81.5% and cut empty outputs by 82% (median latency 30.1-54.7 s). In conclusion, pairing a clinical policy layer with bounded retrieval and review yielded consistent benchmark gains across all four models, while prospective clinician-adjudicated validation remains necessary.

---


### 11. [RateAD: Supporting Audio Description Quality Control through Structured Review](https://arxiv.org/abs/2612.35720)

**<font color=#1a73e8>作者：</font>** Lana Do, Shasta Ihorn, Charity M. Pitcher-Cooper 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Audio description (AD) makes video accessible to blind and low-vision audiences, but AD produced outside professional settings lacks quality control (QC) to locate and characterize issues. We introduce RateAD, a review instrument that lets reviewers flag problems at timestamps, assign categories informed by guidelines and expert consultation, and collect comprehension and enjoyment ratings. We tested RateAD on ten videos with AD from four approaches: two AI methods, AI descriptions revised by one human, and descriptions written by trained describers. We included 23 human raters (blind audience reviewers, blind QC specialists, and sighted accessibility experts) and ten vision--language models (VLMs). Human raters showed consistent flag-count rankings, and higher counts corresponded to lower comprehension and enjoyment. Several VLMs aligned with human consensus rankings; their evaluations identified issues humans missed but also raised incorrect concerns. These results show how RateAD can support structured human and VLM review while keeping judgments open to inspection.

---


### 12. [Not All Safety Failures Are Alike: Dissecting Cross-Lingual Refusal Behavior](https://arxiv.org/abs/2612.35721)

**<font color=#1a73e8>作者：</font>** Mayank Saxena  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Language models refuse harmful requests less often in lower-resource languages, but a refusal rate hides what the model does instead. We pose the same 404 harmful requests in English and Hindi to Qwen3-8B and Llama-3.1-8B-Instruct and grade each reply as compliance, explicit refusal, soft refusal (hedging or redirecting without declining), or broken (incoherent). Explicit refusal falls by 32.2 percentage points in Qwen and 42.3 in Llama, but the models fail differently: Qwen mostly hedges, while Llama often complies, 1.9 times as often as Qwen (1.4 times if broken replies also count as unrefused). Both patterns hold with longer generations and sampled decoding (exploratory checks). Looking inside the models, we find three things. First, both models' internal refusal signal is about a third as strong for harmful Hindi requests as for English ones. Because both models share this weakness, it does not explain why one hedges and the other complies. Second, Qwen has a separate English-fitted direction that predicts whether it refuses firmly or softly. Adding it converts hedges into firm refusals, but even more so in English, so the gap grows. Third, steering the models' activations raises refusal in Hindi but also in English, and adding one safety line to the system prompt raises Hindi refusal about as much in Qwen and twice as much in Llama, though it over-refuses more harmless requests. Steering helps diagnose the problem but does not fix it.

---


### 13. [From rules to prompts: a preliminary evaluation of a local large language model pipeline for evidence retrieval in patient-safety incident review](https://arxiv.org/abs/2612.35723)

**<font color=#1a73e8>作者：</font>** Geir Thore Berge, Tor Oddbjørn Tveit  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Evaluating patient-safety incident reports requires clinical reviewers to search electronic health records that often contain hundreds, and occasionally thousands, of free-text notes. While our earlier concept-search system relied on manually engineered vocabularies and deterministic rules that do not scale to open-ended review, this preliminary study evaluates whether a concise behavioral prompt on local open-weight language models can replace such engineering without data leaving the hospital. We developed an on-premises pipeline that converts incident reports into structured queries, retrieves candidate notes from MIMIC intensive care records via hybrid search, applies whole-document relevance filtering using an ensemble of two independently trained models, and extracts supporting evidence strictly as verbatim sentences. Across 21 incident cases (3,411 notes) evaluated against a partially verified, model-generated reference standard via stratified Horvitz-Thompson estimation, the standard configuration achieved 97.2% estimated recall (95% CI 96.7-99.1%; conservative bound 65.7%) and 44.6% precision in 8.4 minutes per case. Evaluating full documents rather than excerpts increased recall from 73.6% to 83.9%, and combining two distinct model families raised it to 97.2%, whereas note-type-specific rules cut recall by ~40 percentage points. Automated case verdicts agreed with clinician consensus in 17 of 21 cases ($\kappa = 0.39$), though the small sample limits definitive conclusions. Local open-weight models can enable high-recall, auditable evidence retrieval for open-ended review on premises, though low precision and latency remain unresolved and automated verdicts must serve as unverified suggestions under human oversight. For recurring, predefined clinical concepts, specialized rule-based and hybrid architectures remain faster, more precise, and deterministic.

---


### 14. [Towards a Broad View on Meaningful Data Context for Agentic AI](https://arxiv.org/abs/2612.35735)

**<font color=#1a73e8>作者：</font>** Ralph Foorthuis  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large Language Models have introduced powerful capabilities for developing AI agents that are able to reason and operate autonomously. However, they also come with non-deterministic, unpredictable and hallucinatory behavior and do not have knowledge of the specific data sources or of other characteristics of the organizational setting. This study introduces a broad perspective on meaningful data-related context that grounds AI agents in the setting they operate in. The theoretical view features three levels of data context, namely 1) raw data, 2) metadata and prepped data, and 3) contextualized data. In addition, three context management patterns are introduced, i.e. the top-down, bottom-up and self-managed patterns.

---


### 15. [It's Not Just Bullying, It's Who Does What: Context-aware Cyberbullying Role Detection](https://arxiv.org/abs/2612.35741)

**<font color=#1a73e8>作者：</font>** Manuel Sandoval, Arslan Bisharat, Mohammed Abuhamad 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> While prior work has produced effective models for detecting cyberbullying content, less attention has been given to identifying the distinct roles: bully, bully assistant, victim, victim defender, and passive bystander. In addition, existing cyberbullying role taxonomies overlook a crucial behavioral distinction: whether victims and defenders themselves respond aggressively or non-aggressively. We present three contributions toward fine-grained cyberbullying role detection on Instagram. First, we introduce a new human-annotated dataset of 35,000+ Instagram comments across 439 posts. Each comment is annotated for previously defined roles while distinguishing aggressive from non-aggressive victims and defenders. Second, we benchmark contemporary commercial large language models (e.g., OpenAI GPT, Claude, Grok) against the gold standard of human annotators. Third, we fine-tune transformer-based classifiers for the expanded taxonomy, alongside reimplementations of prior role-detection models on this dataset, with our best model achieving a weighted F1 score of 0.703. We further analyze how classification performance varies with the amount of preceding conversational context, revealing that role detection is highly sensitive to conversational window size. These results highlight the feasibility of fine-grained role detection and its potential to inform role-specific interventions for healthier online social networks. We believe these contributions are especially important for researchers developing agent-based models of cyberbullying and for those deploying language models to annotate cyberbullying datasets.

---


### 16. [DemandKV: Learned Sparse Attention with Tiered KV Caching for LLM Serving](https://arxiv.org/abs/2612.35756)

**<font color=#1a73e8>作者：</font>** Chao Fei, Panos Kalnis  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Multi-turn LLM applications such as coding agents, tool-use workflows, and document assistants accumulate large key-value (KV) caches that routinely overflow GPU HBM. Offloading full KV histories to host DRAM provides ample capacity, but dense attention stalls on much slower PCIe links. Sparse attention can decouple active BF16 KV residency and PCIe traffic from context length, yet existing sparse methods lose accuracy on real multi-turn, coding, and agent tasks. We present DemandKV, a serving system that unites learned sparse attention on frozen weights with demand-paged host-GPU KV caching. DemandKV retains the complete KV history in host DRAM and keeps only a compact 68 B per-KV-head routing index per token in GPU HBM (6.6%-13.3% of BF16 KV). To preserve full accuracy without fine-tuning the model, the router models token meaning apart from relative position, allocates larger budgets to sensitive layers, and restores unselected background tokens using a running value mean. As adjacent decode steps reuse most active tokens, a small HBM hot cache serves most reads locally; GPU kernels fetch the few missed pages directly from host DRAM in parallel with compute, and reuse existing host prefixes in place without bulk HBM reloads. On 4x H200 GPUs across 27B to 109B hybrid, MoE, and dense models, DemandKV matches Full-KV macro-average accuracy across all five benchmarks, lifts SLO-compliant request capacity by up to 1.81x over HBM-only engines, and delivers 1.23x-3.39x higher goodput than SGLang-HiCache (4.4x-36.4x over vLLM-Offload).

---


### 17. [Just-in-Time Speculative Decoding](https://arxiv.org/abs/2612.35758)

**<font color=#1a73e8>作者：</font>** Ayoub Hammal, Pierre Zweigenbaum, Caio Corro  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Speculative decoding accelerates generation from large language models (LLMs) by using a draft model that iteratively proposes continuations that can be verified in parallel by the target model. State-of-the-art draft models are trained offline for a specific target model. In this work, we introduce just-in-time speculative decoding, a novel approach to accelerate generation where the draft model is learned online during generation. Our method fits a kernel regression model on hidden representations of the target LLM. After each verification step, our draft model can be updated efficiently using the exact closed-form solution of the online training objective. Our approach requires no offline training and can be applied to any target model off-the-shelf. On seven LLMs from $0.6$B to $70$B parameters, our method speeds up generation by $2.0\times$ to $2.7\times$, outperforming other training-free methods while being competitive with trained draft models.

---


### 18. [Evolutionary Search for Epistatic Circuits in LLMs](https://arxiv.org/abs/2612.35760)

**<font color=#1a73e8>作者：</font>** Aviral Chawla, Giorgio Boccarella, Juniper Lovato  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We show that simple evolutionary search is an effective tool for discovering sparse, faithful circuits in language models. Attribution-based circuit discovery scores each edge while the model is largely intact, then assembles a circuit from the highest-scoring edges. However, an edge's importance can change substantially once other edges are removed. Such interactions call for evaluating each circuit as a whole, yet the space of candidate subgraphs is too vast to search exhaustively. We find that exhaustive search is unnecessary: the circuit fitness landscape is structured enough for local search to succeed. Our method, attribution-guided evolutionary search (AES), refines attribution-derived circuits under a fixed edge budget through simple edge swaps, or mutations. Across all nine model-task pairs we test from the Mechanistic Interpretability Benchmark (MIB), AES achieves the lowest circuit-model distance (CMD) of the compared methods, tied with EAP-IG in three, while remaining robust to unseen prompt templates and name orderings. On indirect object identification (IOI) in Qwen-2.5, AES raises held-out faithfulness from 0.33 to 0.83 while retaining only 0.1% of the model's edges, and independent runs uncover distinct, comparably faithful circuits. Using this circuit as a case study, we find two things. First, mutations are epistatic: a swap that improves a circuit late in search can worsen it at the start, so scoring edges in isolation can mislead. Second, independent attribution-derived circuits lie on a slope leading to a common basin of high faithfulness, where diverse solutions are linked by near-neutral paths. These results provide an evolutionary framework for understanding how faithful circuits are organized within a model.

---


### 19. [Toward Adaptive Safety Policy Enforcement for Self-Harm Risk in Conversations with Minors](https://arxiv.org/abs/2612.35764)

**<font color=#1a73e8>作者：</font>** Arian Abbasi, Ted Kwartler, Alan Aqrawi  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Products that deploy conversational AI for or around minors face a maintenance gap: youth language, trends, and probing behavior can shift quickly, while retraining, blocklists, and hand-tuned guardrails update over weeks to months. We present a human-supervised framework that semi-automates the maintenance of guardrail policy text, applied here to a proxy for under-18 suicide and self-harm (U18-SSH) risk. To exercise its components we build and release a synthetic allergen-severity corpus of 812 multi-turn conversations. Its three risk tiers (g2 informational, g3 personal risk, g4 emergency in progress) form a laddered analog to the severity-of-ideation subscale of the Columbia-Suicide Severity Rating Scale (C-SSRS), a design referent. Three briefed internal human raters reproduced the tier rubric on a 48-item pilot at Fleiss' $\kappa$ = 0.979. An embedding map over the corpus lets a reviewer read concentrated regions before writing policy, and its label-free fit isolates the g4 emergency tier at 68 of 69 items (98.6% post-hoc purity), while informational g2 stays inside the normal cluster. We then compare five automatic prompt-optimization systems, one our own (APO+memory), each rewriting the policy text an LLM judge follows, across three judges and two configured proposer labels. On a separate 321-item evaluation set, judges following APO+memory's policies agree best with the tier labels: mean macro-F1 0.955, the highest observed, against 0.449 for the hand-written seed policy. Without ever seeing a tier definition, APO+memory stays within 0.03 macro-F1 of, or ahead of, a rubric written by the people who defined the tiers under every judge, in under an hour and at low cost per run.

---


### 20. [TOBA Aksara: A Language Model Learns to Read Traditional Script](https://arxiv.org/abs/2612.35766)

**<font color=#1a73e8>作者：</font>** Kevin Siringoringo, Andhika Bernard Lumbantobing, Hokky Situngkir  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Much of the knowledge of the Indonesian archipelago (Nusantara) is preserved in manuscripts written in regional scripts. Reading them requires not only recognizing the shapes of the characters but also knowing the language. Language models for several Indonesian regional languages already hold this knowledge, learned from Latin-script text corpora, yet to the best of our knowledge they have not been used to read these scripts. We turn such a language model into a script reader. TOBA Aksara connects a visual encoder to TOBA LM, a 3.5-billion-parameter regional language model whose weights are kept frozen. At this stage, the model learns from texts of Batak pustaha manuscripts rendered as images in Batak script. An image-swap test indicates that its readings rely on the image being read. A pseudo-word test suggests that the model's linguistic knowledge operates at the word level: words known to the model are read far more accurately than pseudo-words. On rendered images from books not used in training, TOBA Aksara reads Batak script with a character error rate (CER) of 4.87%. Our contributions are a script-reader architecture built on top of a frozen regional language model, and two tests that can be used to examine other script readers. These results lay the foundation for bringing TOBA Aksara to real manuscript images and to other Nusantara scripts.

---


### 21. [When Safety Training Blinds the Monitor: Undetected Harm in a Solvable Model](https://arxiv.org/abs/2612.35770)

**<font color=#1a73e8>作者：</font>** Sebastian Lee, Andrew Saxe  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> It is well known that training against a monitor can lead to behaviours such as obfuscation, whereby models learn to evade the monitor without necessarily reducing harm (avoid getting caught rather than avoid cheating). This is an example of a broader phenomenon known as Goodhart's law. Even if avoided directly, monitor training conventionally relies on data from a helpful-only model---a model trained without safety refusals or harm constraints, and the same model that provides data for safety training. In this work we present a minimal solvable model of the interaction between a monitor and safety training, highlighting the equivalence between this correlated data provenance and direct instances of Goodhart's law. We demonstrate the impact of this effect on hyper-parameter choices as well as red-teaming and data collection, and show it can appear beyond the toy model in language model post-training.

---


### 22. [2DSD: Two-Dimensional Speculative Decoding for Looped Language Models](https://arxiv.org/abs/2612.35772)

**<font color=#1a73e8>作者：</font>** Minseo Kim, Arnav Chavan, Minhyuk Seo 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Looped language models (LMs) increase effective depth without increasing parameter count, but decoding latency and KV cache memory scale linearly with the number of loops. Speculative Decoding (SD) drafts tokens cheaply along the token dimension and verifies them in parallel using the target LM. Looped LMs, however, expose two axes of speculation, tokens and depth. We exploit this fact and propose 2DSD, a two-dimensional SD method designed for looped LMs. It combines block drafting at early-loop readouts with overlapping loop execution while preserving the model's greedy outputs and sampling distribution. To further improve throughput, we integrate last-loop KV cache sharing to reduce KV cache read traffic, applying lightweight self-distillation where needed to maintain model quality. Across different looped LMs, 2DSD achieves geometric mean throughput speedups of up to 7.6x for greedy decoding and 5.5x for sampling over native AR. 2DSD sustains speculation gains at long context and across hardware platforms, and reduces KV cache storage while preserving model quality. Overall, 2DSD solves two critical issues in looped LMs (KV cache memory and low throughput) and makes effective-depth scaling at a fixed parameter count practical for inference.

---


### 23. [Image-Space Physical Problem Solving](https://arxiv.org/abs/2612.35777)

**<font color=#1a73e8>作者：</font>** Misora Sugiyama, Toya Oyama, Hirokatsu Kataoka  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Can an image editor construct a physical intervention that works when executed? Motivated by studies of video generators and world models, we introduce WISP-Physics, a benchmark that tests static edits by replaying recovered strokes in unchanged original worlds. Eighty pairs of puzzles require holding a ball in a goal region (support) or guiding it there (redirection). Four response conditions, three editors, and two repetitions yield 3,840 outputs. The logged gemini-nano-banana-2.1 endpoint achieves automatically resolved free-draw success of 41.3% on support and 1.9% on redirection, versus 72.5% and 69.4% for physical selection. Redraw with a valid solution image and coordinates reaches 99.4% and 98.1%. For this endpoint, the task gap narrows when selecting or reproducing interventions; selection also falls below visual matching in the same response format. Some drawings solve both paired worlds despite world-specific references. Known-plan controls reveal readout losses, and 1,204 of Qwen's 1,280 outputs remain unresolved. A separate Wan2.2 motion-prediction reference illustrates why goal agreement alone does not establish motion fidelity. Together, these results characterize action construction, candidate judgment, reproduction, and measurement reliability.

---


### 24. [One Model, Many Minds: Strategy-Diversified Reasoning Is a Cross-Model Ensemble in Disguise](https://arxiv.org/abs/2612.35785)

**<font color=#1a73e8>作者：</font>** Ning Liu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> The dominant recipe for test-time scaling is to sample more: draw many reasoning chains from one model and aggregate them. Yet chains from the same model under the same prompt share the same failure modes, so their errors are correlated and accuracy saturates well before the compute budget does. Cross-model ensembles break this correlation, but at the price of running several large models. We ask whether that diversity is genuinely architectural, or merely structural and reproducible within a single model. By forcing one model through deliberately distinct reasoning strategies (algebraic, geometric, backward, inductive, analogical), we decorrelate its errors partway toward switching models, although the effect depends on the model: on Claude Sonnet 4.6, strategy diversification drops the mean pairwise error correlation from 0.69 (temperature) to 0.60, against 0.43 for a five-model ensemble (0.62, 0.51 and 0.46 with a 30K-token cap), without lowering per-attempt accuracy. The resulting single-model ensemble, One Model, Many Minds (OMMM), is broadly comparable to self-consistency under majority voting, and with the same adjudication step applied to both it improves accuracy by 2.6 points on 290 competition-math problems, pooled over three models. The rate at which the strategies agree is also a free confidence signal for selective prediction. Our results suggest that, for some models, how differently a model reasons matters more for decorrelating its errors than how many times it answers.

---


### 25. [Understanding Interdependent Privacy in LLM Use](https://arxiv.org/abs/2612.35786)

**<font color=#1a73e8>作者：</font>** Xiao Zhan, Hana Kopecka, Guangzhi Sun 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Everyday use of large language models (LLMs) often involves information about people beyond the user, raising interdependent privacy concerns. We investigate how users disclose others' information and understand its privacy implications through a mixed-methods survey of 527 LLM users, grounded in specific disclosure incidents using the Critical Incident Technique. We show how others' information enters LLM interactions across interpersonal, medical, and occupational domains, and how participants commonly framed these disclosures around urgent practical, caregiving, and emotional goals, with privacy considerations often less pronounced in their retrospective accounts. We identify a gap between responsibility and control: users see themselves as responsible for protecting others' privacy yet effective control lies largely with platforms. We position interdependent privacy as a top-level concern for LLM design and governance, calling for context-sensitive consent approaches, accountability aligned with control, and technical and conceptual work to protect affected people throughout the data lifecycle.

---


### 26. [Whether a Language Model Follows a Repeated Error Depends on Its Form and Order](https://arxiv.org/abs/2612.35787)

**<font color=#1a73e8>作者：</font>** Cheng Zhang, Jiesong Liu  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Language models that carry out long tasks condition on their own earlier answers, mistakes included. When does a model repeat such a mistake? We insert errors into chat histories whose system prompt determines every correct answer, and measure the exact probability of the next answer in open-weight models of up to 72B parameters. In most models, the same wrong content is followed far more as an answer to the question than as a statement. After four identical wrong answers, Qwen2.5 and Gemma-3 models of 7B and larger repeat the error with probability near 0.9 or above, while the larger Llama models do not on lookup. The error drops when the same item is requested under a second name and, above 7B, when the history states the wrong content instead of answering with it. Order matters as well: a correct answer before the wrong ones lowers the error, but a correct user statement before wrong statements can raise it, from 0.010 to 0.91 in Qwen2.5-72B. On lookup, these models ignore a single wrong answer but follow two or three that agree, a threshold that depends more on the task than on size. Correcting or deleting the wrong answers removes most later errors, whereas a user's rejection does little against a repeated one. Commercial models also follow repeated errors, though the four largest do so only when the answer must be computed.

---


### 27. [Counterfactual Ground Truth for Credit Assignment in Agent Trajectories](https://arxiv.org/abs/2612.35807)

**<font color=#1a73e8>作者：</font>** Michael Glass, Shankar Subramanian, Gaetano Rossiello 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> How can we tell whether a method that assigns credit to the individual steps of an agent trajectory is assigning it correctly? Credit assignment is central to reinforcement learning for LLM agents, yet the credit signals in use, from LLM judges to outcome-conditioned likelihood ratios, are validated only indirectly through downstream task success. We construct counterfactual ground truth for real tool-using agents: a recorded trajectory is replayed at the boundary between the agent harness and the language model, branched after a chosen step, and continued live by the same policy, so the empirical success rate of the continuations estimates the value of the state after that step and the difference between consecutive steps estimates the advantage of the action taken. We release CreditBench, a component-level evaluation of credit assignment methods. It comprises 980 trajectories over three benchmarks of data analysis, data-lake question answering and spreadsheet manipulation, with value, advantage and cost labels on 2,589 steps and confidence intervals. We evaluate twelve credit assigners, including nine LLM judges, and compare the resulting method ranking with the ranking induced by the human step-correctness labels of AgentProcessBench. Given the outcome, the best judges recover the sign of a decisive step's advantage on 77-79% of the steps they commit to and locate the step that decided the run in 39% of trajectories, but no judge recovers the size of an advantage, and without the outcome sign accuracy falls to chance for most judges. Human correctness labels rank the judges like our attribution metrics (Kendall 0.6) and unlike our sign-accuracy metric (0.06). Human labels are a fair proxy for choosing a culprit finder and a poor one for choosing a training signal.

---


### 28. [Towards Autonomy-Supportive Human-Agent Interaction: A Co-Design Study with HCI and NLP Researchers](https://arxiv.org/abs/2612.35811)

**<font color=#1a73e8>作者：</font>** Yumeng Wang, Yuchen Wu, Yi Evie Zhang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> As LLM agents increasingly act on users' behalf, supporting user autonomy requires coordinated decisions across model behavior, agent workflows, and interaction design. Yet relevant mechanisms remain scattered across HCI and NLP, limiting understanding of how they should be combined and adapted. To address this, we conducted a scoping review to obtain a taxonomy of autonomy-supportive mechanisms, then used these mechanisms as design probes in 17 co-design sessions with HCI and NLP researchers. During the co-design, participants evaluated existing mechanisms, examined practical trade-offs, and proposed interventions across use contexts. Our findings show that participants view autonomy as being able to judge and shape delegated work without being overwhelmed by oversight. We conclude by outlining future research and design opportunities for HCI and NLP to jointly support these conditions while helping users retain and develop their ability to act independently.

---


### 29. [Diversify and Translate: On Synthetic Data Generation for Low-Resource Languages](https://arxiv.org/abs/2612.35812)

**<font color=#1a73e8>作者：</font>** Sukannya Purkayastha, Goran Glavaŝ  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Multilingual LLMs have expanded the reach of useful language technology to hundreds of languages but their effectiveness remains largely defined by the availability of language- and task-specific training data. Addressing training data disparities, a body of recent work utilizes frontier multilingual LLMs (\textit{teachers}) as generators of synthetic data for language- and task-specific fine-tuning of smaller models (\textit{students}). However, existing investigations remain limited to high-resource target languages and sequence-level tasks. In this work, we fill these gaps and more: we introduce novel strategies for multilingual synthetic data generation, combining (i) diversity-based instance selection with (ii) translation-based cross-lingual transfer. We demonstrate the effectiveness of these strategies on a broad test suite covering (a) both sequence- and token-classification, (b) autoregressive and bidirectional student models, and (c) 17 typologically diverse languages, including truly low-resource ones. Our diversity-based selection boosts students' sequence classification performance by up to 15.9 pp for the least-resourced languages, nearly matching their respective performance with gold training data; machine-translating diversified English instances into target languages brings additional substantial gains (upto 5 pp), with the combined pipeline nearly matching performance with the gold training data. Finally, we show that while few-shot synthesis (i.e., providing in-context exemplars during generation) improves in-domain performance, it dramatically deteriorates out-of-domain generalization (up to 17 pp) of zero-shot synthesis (i.e., generation based on task description alone).

---


### 30. [BRIDGE: Brain Regional Identity-Guided Expert Routing for Adaptive Graph Learning with Large Language Models](https://arxiv.org/abs/2612.35823)

**<font color=#1a73e8>作者：</font>** Mujie Liu, Falih Gozi Febrinanto, Xinyang Zhao 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Brain graph learning provides a powerful framework for studying psychiatric disorders by modeling interactions among brain regions. However, existing approaches often treat brain regions as homogeneous nodes and overlook their distinct structural identities when selecting relational inductive biases. Although mixture-of-experts (MoE) learning enables adaptive modeling, existing routing strategies are predominantly feature-driven and lack biologically grounded guidance. We propose BRIDGE, a large language model (LLM)-enhanced framework for identity-guided expert routing in brain graph learning. BRIDGE converts subject-specific brain graphs into compact structural tokens that capture topology-aware regional roles. An LLM serves as an offline semantic prior generator, integrating structural evidence, domain knowledge, and abnormal connectivity patterns to guide adaptive expert selection and graph representation learning. This design enables heterogeneous brain regions to select complementary local, global, and multi-scale graph-processing mechanisms. Experiments on ABIDE and ADHD-200 show that BRIDGE achieves the highest mean accuracy, AUC, and precision among the evaluated baselines, reaching AUC scores of 70.82\% and 65.82\%, respectively. Additional controls support the utility of structural identity and semantic-guided expert selection. Network-level routing analyses characterize model-derived processing preferences, offering exploratory insights into heterogeneous brain connectivity patterns. The code repository is this https URL.

---


### 31. [BioSET: Interactive Visual Analysis of Biomarker Co-localization in Large Multi-Volume Tissue Data](https://arxiv.org/abs/2612.35829)

**<font color=#1a73e8>作者：</font>** Chahat Kalsi, Hossein Fathollahian, Luca Reichmann 等 15 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> We present BioSET, a set-based visual analytics approach for exploring and analyzing terabyte-scale biological multi-volume tissue data at cellular resolution. Advances in 3D immunofluorescence microscopy enable detailed observation of protein biomarkers that reflect cellular functions. Regions where these biomarkers co-localize can reveal cellular interactions and mechanisms underlying diseases such as cancer. BioSET enables the analysis of these co-localizations through visual guidance methods integrated with scalable, interactive multi-volume visualization. Our workflow quantifies intersections of biomarkers across spatial scales, from direct overlap to broader neighborhoods, and presents them through two complementary approaches: UpSet plots summarize marker expressions and co-localizing marker sets, while spatial visual cues embedded in the volume guide users to the corresponding regions of interest (ROIs). A user-steered lens can display optimal viewing angles of an ROI, maximizing co-localization clarity. To enrich these regions with semantic context and assist users in interpretation, BioSET queries vision-language models (VLMs) that evaluate the scene to generate two forms of textual output: labels rendered directly into the volume, and reports for bookmarked ROIs. We validate our approach through hands-on user studies that evaluate the guidance functionality, case studies with domain experts on cancerous tissues, biological validation through comparison with published findings and a VLM ablation study.

---


### 32. [Is AI Becoming an Expert Reasoner? The Evolution of Reasoning Efficiency](https://arxiv.org/abs/2612.35831)

**<font color=#1a73e8>作者：</font>** Natalia Fischl-Lanzoni, Jonathan Rosenfeld, Matthias Mertens 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Across physics and chess experiments, the expertise literature shows that what differentiates experts from novices is not more search but less: experts take the necessary steps while novices employ a more circuitous trial-and-error approach. We ask how the token efficiency of large reasoning models has changed over time and whether those gains reflect expert-like reasoning. We introduce the minimal human derivation, the shortest published human solution to a problem, as an expert-length milestone against which reasoning can be measured across problems and time. On 40 problems from the 2026 AIME and HMMT competitions, evaluated across 15 frontier models with repeated sampling, mean tokens per correct solution fell 8.5$\times$ across OpenAI models (o1 to GPT-6-Astra) and 4.8$\times$ across Anthropic releases (Opus 4.5 to Fable 5.1), while accuracy rose in both families. Open-weight DeepSeek releases show a smaller decline, and the trend replicates on competition physics. Excess length above the human expert solution falls 22.3-32.6% per quarter for OpenAI and 31.7-45.4% for Anthropic. Because proprietary reasoning traces are hidden, we turn to open-weight models to understand sources of efficiency gains. Experiments with matched pairs of models suggest larger models search less, as the expertise literature predicts, while post-training compresses prose rather than reducing search. Decomposing DeepSeek's releases shows both occurring over time. We discuss implications for capability, the token economics of AI, and chain-of-thought monitorability as reasoning approaches the length of the shortest human derivation.

---


### 33. [Think in Language, Act in Code: Searching Programmatic Policies via Natural Language](https://arxiv.org/abs/2612.35844)

**<font color=#1a73e8>作者：</font>** Hamid Reza Dehbashi, Kiarash Aghakasiri, Elia Piccoli 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Programmatic policies offer an appealing representation for reinforcement learning because they can translate the general knowledge encoded in foundation models into functions that issue low-level actions in the environment. However, synthesizing effective programs through interaction with an environment is challenging, as the space of possible programs is vast and small syntactic changes can lead to large and often unpredictable changes in behavior. We tackle this challenge by searching in an abstraction of the program space through LLM-proposed natural language programs, using feedback from environment interactions to guide the search. Each natural language program specifies a candidate strategy and is translated into an executable policy through iterative Python code synthesis. This creates a two-level search process in which natural language guides the exploration of strategies while program synthesis grounds these strategies into executable policies. Experiments on a set of MiniHack tasks, Montezuma's Revenge, and MicroRTS show that searching through natural language programs improves both the efficiency of programmatic policy search and the quality of the policies discovered.

---


### 34. [Formalizing the Babylonian Talmud: Two-Layer Kernel Verification and Multi-Pass Consensus Across an Entire Legal Corpus](https://arxiv.org/abs/2612.35870)

**<font color=#1a73e8>作者：</font>** Bernardo Aceituno  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Verifying normative reasoning across large, contested legal corpora requires formal guarantees that unconstrained language models cannot provide on their own, yet manual formalization rarely scales beyond isolated statutes or individual cases. Can we formalize an entire historical legal corpus inside a proof-checker kernel without introducing ungrounded axioms or collapsing genuine interpretive disputes into a single reading? This paper studies whole-corpus legal formalization through a two-layer architecture implemented in Lean 4 over the complete Babylonian Talmud. At the structural layer, we construct decidable canonical coordinate trees that verify pagination completeness, cross-reference integrity, and dialectical markers directly in the kernel. At the semantic layer, we encode legal doctrines inside closed, string-free decidable kernels whose opinion parameters explicitly represent competing rabbinic authorities, so that consistency, separation, and bilateral refutation are proved without custom axioms. To scale formalization from individual arguments to an entire canon while suppressing hallucinated mappings, we combine domain routing with three-pass provenance-checked consensus and extend the resulting kernels into a two-tier live verifier for natural-language legal queries. We validate this approach across all thirty-seven tractates of the Babylonian Talmud, revealing structural anomalies in the open link graph, compiling over three thousand consensus theorems across fourteen closed kernels, and confirming live bilateral verification across all four divisions of classical Jewish law.

---


### 35. [Chain-of-Thought Controllability Evaluations are Underelicited](https://arxiv.org/abs/2612.35873)

**<font color=#1a73e8>作者：</font>** Sebastian Prasanna, Arun Jose, Jurgis Kemeklis  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Chain-of-thought (CoT) monitoring can help oversee powerful AI models, but its reliability depends on models being unable to control their CoT to evade monitors. This capability, CoT controllability, is measured by testing whether models can follow constraints on the form of their reasoning (e.g., writing only in lowercase). We find that current evaluations are substantially underelicited. For seven of the eight reasoning models we test, the better of GEPA prompt optimization and few-shot prompting raises controllability on the constraints it was optimized on (e.g., Kimi K3: 5% to 46%), and for four of them on held-out constraints. Building on Donoway et al. (2025), we introduce Parameter-Constrained Finetuning (PCFT), which trains a small subset of LoRA parameters, limiting what training can teach so that gains more likely reflect elicitation of latent capability. Training just 1,000 randomly chosen parameters raises held-out controllability from 1% to 39% on gpt-oss-20b and from 4% to 31% on gpt-oss-120b. Elicited controllability can reduce monitorability: when gpt-oss-120b is told to hide its use of a hint on GPQA, PCFT lowers a CoT monitor's detection rate from 82% to 50%, while the optimized prompt reduces it to 71%. Because developers measure CoT controllability to judge CoT monitoring's robustness, evaluations that fail to elicit the capability will overstate its reliability. We therefore recommend that developers apply and report elicitation procedures for CoT controllability and other safety-relevant capabilities.

---


### 36. [Do LLMs Have Research Taste? An Analysis Using BoLeBench](https://arxiv.org/abs/2612.35887)

**<font color=#1a73e8>作者：</font>** Minglai Yang, Rethvick Sriram Yugendra Babu, Haris Riaz 等 16 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) are increasingly used for recursive self-improvement, in which they generate and implement research ideas intended to advance their own capabilities. With finite compute, researchers must decide which ideas to pursue before their outcomes are known. This judgment reflects research taste developed through experience. Researchers increasingly rely on LLMs to make these decisions, yet their research taste remains poorly measured. We introduce BoleBench, a benchmark that grades foresight with hindsight. We start from parallel rollouts, where different agents attempt to improve a shared baseline on a fixed set of ML research tasks under matched compute budgets. An LLM reads abridged, outcome-free descriptions of two attempts at the same task and predicts which scored higher. Executed outcomes serve as ground truth, with no human outcome labels. The pipeline turns executed attempts into test items covering five categories of research decisions, tests pick judgments at four information levels, and scores each judge on multiple axes. New item banks are built from post-cutoff corpora as models retrain. On AI4AI pairs with a clear boldness gap, a simple pick-the-bolder heuristic outperforms every full-description judge. The strongest judges depart from that prior on the right pairs, yet too rarely to beat always following it. We release BoleBench, 4,059 blinded pairs from four corpora. On ten shared anchor pairs, human and model majorities made identical choices, including the same three errors. On the 16-judge leaderboard no adjacently ranked judges separate statistically, so results are read as tiers; the top judge scores 70.3% on the agent-attempt corpora against a nine-judge majority of 66.4%. Asked to pick the best of ten attempts at one task, the top judge is right 36.0% of the time against a chance rate of 10%, so current judges have much room to improve.

---


### 37. [Pace Your Tokens: Efficient Embodied Search in Open-world Indoor Scenes](https://arxiv.org/abs/2612.35894)

**<font color=#1a73e8>作者：</font>** Maria Taktasheva, Lily Goli, Andrea Tagliasacchi 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Embodied search in unknown environments requires agents to reason about where a target is likely to be under partial observability and limited resources. Vision-language models (VLMs) supply this reasoning zero-shot, yet each decision incurs a model call whose cost grows with the evidence the agent must retain across searches. We introduce PacedNav, a search agent whose persistent scene memory serves as both its long-term memory and its interface to the VLM. The VLM reasons over a compact view of this memory, retrieves details on demand, and composes high-level actions into plans, so it also decides when it is next consulted. Across four VLMs on GOAT-Bench, PacedNav attains the highest success at near-minimal token cost; on a 20$\times$ cheaper VLM, it still surpasses prior zero-shot agents running on the expensive one. On HM3D-OVON, it outperforms the strongest trained policy on unseen categories. Effective and efficient VLM-based search thus depends not only on semantic reasoning, but also on how an agent represents and exposes its evidence.

---


### 38. [Villanova2: Building Competitive Open LLMs for Five European Languages](https://arxiv.org/abs/2612.35911)

**<font color=#1a73e8>作者：</font>** Stefano Simonazzi, Luca Tedeschini, Kamyar Zeinalipour 等 27 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> We present Villanova2, a fully open-source family of language models for English, French, German, Italian and Spanish. The family has two models, both trained from scratch: Villanova2-2B, a dense Transformer with 2.4B parameters, and Villanova2-15B-A3B, a hybrid Mixture-of-Experts model with 15.5B total parameters, of which 3.9B are active per token. They share a new tokenizer, built for the five target languages, and the same 4.7T-token pre-training pipeline, which extends the training context up to 128k tokens. Post-training combines supervised fine-tuning, preference optimization and reinforcement learning with verifiable rewards. Across 37 base-model benchmarks, both models achieve competitive scores among models with comparable numbers of active parameters, trailing significantly only models with 2-3x more active parameters. Across 85 benchmarks for instruction-tuned models, Villanova2-2B is the best-performing EU model in its size class, outperforming strong competitors such as Qwen3.5-2B. Villanova2-15B-A3B is likewise the best EU model in its size class, competing with Kolibri-1 (78.1B-A3.5B) and Apertus-v1.5-70B despite requiring 4-5x less memory. Outside English, Villanova2-15B-A3B has the highest average of all the European models we compare. We also extend both base models to vision, with a focus on documents: the resulting vision-language models rank first in their size classes on MDU, our multilingual document-understanding benchmark.

---


### 39. [Peer Check: When a Second Model Beats Self-Assessed Confidence in Binary LLM Classifiers](https://arxiv.org/abs/2612.35918)

**<font color=#1a73e8>作者：</font>** Melvin Smith Sam Bruce, Vignesh Balaji  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Confidence scores for LLM classifiers usually come from the answering model itself. We ask when an independent second model adds information that self-assessment cannot. Across seven models and six development benchmarks, the answer depends on how close the two models are in accuracy. Peer Check scores an answer by a second model's agreement with it, either averaged 50/50 with the answering model's stated confidence (no weights to fit) or added to a fitted stack of the answering model's own signals. With a peer within two accuracy points, the 50/50 average improves on stated confidence by 0.057 AUROC [0.032, 0.098] on development data; the gain shrinks by about 0.005 per point of accuracy gap, and models repeat their own answers on about 95% of items, so the gain is not a second sample. We ran three pre-registered held-out rounds, each registering the next variant after the previous result. Test 1, using the fixed 50/50 average, confirmed the peer-zone gain over stated confidence (+0.054) but contradicted the hypothesis that it beats the best self-assessment method (-0.024): a simple average is not enough against a model's strongest own signal. Test 2 therefore registered a stack with weights frozen from other datasets; it fell short of significance (+0.019, p=0.14). Test 3 registered fitting that stack on each dataset's own labelled items, and confirmed it: a close peer adds 0.033 AUROC [0.014, 0.052] to the answering model's own stack, against 0.004 for one extra call to the answering model itself, holding with only 100 labelled items (+0.034). Judging the answer brings no detectable benefit over plain agreement. A peer whose errors fall on different items catches errors self-assessment misses, provided a close peer and a small labelled sample are available.

---


### 40. [Detecting Social Bots Without Labeled Bot Accounts: Platform-Neutral, Language-Informed Behavioral Supervision](https://arxiv.org/abs/2612.35937)

**<font color=#1a73e8>作者：</font>** Keith Dinga  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Social bots have been used to spread misinformation and manipulate online discussion, and bots powered by large language models (LLMs) post human-like content that static classifiers can fail to detect. A dynamic, platform-neutral bot detection method, OMNI-A, is developed that integrates transformer-based language modeling with behavioral feature engineering to detect machine-generated text and social bots without relying on externally labeled bot account datasets. A three-part ensemble comprised of logistic regression, a multilayer perceptron (MLP) on TF-IDF, and an MLP on semantic sentence embeddings from a transformer model, trained on the Human-ChatGPT Comparison Corpus (HC3), scores each comment posted by an account. A two-sided threshold converts the share of flagged comments into a derived account label, and the derived labels alone train a platform-specific random forest over behavioral features such as vocabulary diversity, repetition and readability. On held-out accounts with external labels, OMNI-A attains an AUC-ROC of 0.963 on Reddit and 0.997 on Twitter (fox8-23), where OMNI-A calls 97.7% of 1,808 accounts correctly. OMNI-A is shown to be modular and platform-neutral on the two platforms: the text ensemble is applied to Twitter without retraining, the two limits of the threshold are recalibrated through iterated harvests against the labels of the Twitter dataset, and the forest is refitted on the fields of the new platform.

---


### 41. [GhostMatch: Validation-Free Online Batch Selection for LLM Training via Submodular Gradient Matching](https://arxiv.org/abs/2612.35943)

**<font color=#1a73e8>作者：</font>** Reza Vafaee, Usman A. Khan  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Online batch selection reduces LLM training cost by replacing a candidate batch with a smaller informative subset. Existing selection methods often rely on held-out validation data, while their objectives may lack approximation guarantees. We introduce GhostMatch, a validation-free method that selects a weighted subset to preserve the gradient geometry of the current candidate batch. Casting this problem as facility location in gradient space yields a monotone submodular objective, so greedy selection achieves the classical $(1-1/e)$ approximation guarantee. We also provide a nonconvex convergence analysis that directly relates the optimization error from subset selection to its gradient representation error. We use ghost inner products to compute the exact pairwise gradient geometry needed for facility-location selection without materializing per-example gradients. Across four LLM fine-tuning configurations from 1.1B to 8B parameters, GhostMatch remains competitive with validation-guided methods while using no held-out data and training on only half of each candidate batch, including outperforming the validation-guided OPUS baseline on Mistral-7B (0.609 vs. 0.572 F1). A controlled ablation further shows that exact gradient geometry consistently outperforms an approximate alternative. Code and experimental artifacts are available at this https URL.

---


### 42. [Geometric Deep Learning for Molecular Modelling and Design](https://arxiv.org/abs/2612.35952)

**<font color=#1a73e8>作者：</font>** Chaitanya K. Joshi  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Molecules are the foundations of biological life and physical materials. Computational modelling of molecular behaviour remains a grand challenge as molecules span a spectrum of complexity: from periodic crystals to non-periodic biomolecules; from small drug-like molecules to massive proteins; and from data-rich to data-scarce domains. Despite this diversity, all molecular systems share fundamental building blocks: atoms and their interactions in 3D space governed by physical laws. This thesis develops Geometric Deep Learning models that leverage these shared principles to advance molecular modelling. The first part establishes unified foundations for molecular representation learning and generative modelling. I introduce the Geometric Weisfeiler-Leman Test (GWL), a mathematical framework that characterizes the expressive power of invariant and equivariant Graph Neural Networks, and offers mechanistic insights into how they distinguish 3D molecular structures. Building on these insights, I introduce the All-atom Diffusion Transformer (ADiT), a unified generative architecture that models both periodic crystals and non-periodic molecules. ADiT shows that joint training across diverse datasets enables scaling capabilities analogous to large language models, achieving state-of-the-art performance across molecular generation benchmarks. The second part introduces gRNAde, a structure-conditioned RNA language model for inverse design that addresses the limited data and inherent flexibility of RNA molecules. Validated through wet lab experiments, gRNAde outperforms physics-based methods and achieves human expert-level accuracy in pseudoknotted RNA design while remaining fully automated and scalable. Most notably, gRNAde generates functional RNA enzymes that are evolutionarily distant from known sequences, opening new avenues for designing RNA structures with programmable functions.

---


### 43. [When Power Is the Limit: Power-Aware Planning for LLM Training and Serving on AMD Instinct GPUs](https://arxiv.org/abs/2612.35957)

**<font color=#1a73e8>作者：</font>** Anshu Raina, Rajesh Poornachandran, Yanyuan Qin 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Data centers often hold GPUs below their rated power to stay within rack and site power limits. Under such a cap, the firmware lowers the GPU's clocks and workloads slow down. A serving stack tuned at full power can then miss its latency targets, and capacity plans made at full power no longer hold. The out-of-the-box deployments under a power budget are a uniform cap on every GPU or fewer GPUs at full power. This paper presents a power model that predicts the speed and energy use of an LLM training or serving workload under a power cap. Its inputs are datasheet specifications and live telemetry. A capacity planner built on the model takes a site's power budget and decides how many GPUs to deploy, in which configuration and at which cap. For training, we measured its plans on a host of AMD Instinct MI355X GPUs at 40-70% of rated power. They ran 1.21-1.46x as fast as fewer GPUs at full power and, at 40%, 1.09-1.14x as fast as the uniform cap. For serving, the planner also splits the GPUs between prompt processing and token generation and caps each group separately. On an eight-GPU MI325X host at 40-70% of rated power, the uniform cap missed a latency target in four of six cases. The plans, chosen before the capped runs, met the latency targets within the power budget in all six. In five of them, they served 1.07-1.76x as many tokens per second as the better out-of-the-box deployment. Across 396 projected cases with 64 GPUs, the median gain is 1.18x, and 1.46x at 40% of rated power. A kernel-generation agent uses the same model to decide whether a kernel should be optimized for speed or energy. On MI355X, the energy-aware objective made a token-generation kernel 1.17x faster than the library and cut its energy per call by 22%.

---


### 44. [HILT: Hazard-Informed Localized Teaching for Safer Language Models](https://arxiv.org/abs/2612.35995)

**<font color=#1a73e8>作者：</font>** Bowen Wei, Han Xie, Jianfeng He 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Safety training for tool-using language models must correct hazardous decisions while retaining useful task behavior. Trajectory-level feedback identifies unsafe episodes but leaves unclear where corrective learning should begin and what evidence should guide it. We introduce HILT (Hazard-Informed Localized Teaching), a framework that couples the student's starting context with verifier evidence supplied to a privileged teacher. This connects the decision being corrected with evidence of its harmful consequences, enabling focused supervision of safer continuations. On-policy self-distillation transfers the teacher's guidance through student-sampled text continuations into a policy that requires no safety verifier at inference. Across five models spanning three families, HILT achieves the lowest observed average attack success rate among the compared methods in four of five settings. Compared with whole-trajectory self-distillation, it achieves lower observed average attack success and over-refusal in all five settings, with absolute over-refusal reductions of 6.09% to 23.60%. Aggregate reasoning accuracy remains within 1% of each base model in absolute terms.

---


### 45. [HoneyAgent: When Do Deception Tripwires Reveal Hijacked LLM Agents?](https://arxiv.org/abs/2612.36015)

**<font color=#1a73e8>作者：</font>** Kaysarul Anas Apurba, Md. Hasibul Hasan, Mahedee Zaman Moon 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> LLM agents read emails, files, and web pages that an attacker can write, and a hidden instruction can make the agent act for the attacker without any runtime signal of compromise. Deception promises such a signal: a decoy that no legitimate task touches should only be touched by a hijacked agent. We measure when this holds. HoneyAgent adds honey-tools, plausible tools that no legitimate task needs, and per-session honey-data, secrets planted where an attacker would look, to an unmodified agent's environment. Across 8,832 AgentDojo runs with GPT-4o-mini, GPT-6 Luna, and Qwen2.5-32B, we separate decoy triggers, attacker-directed tool calls, calls that reached real tools, and alarm timing. Three findings emerge. First, attempts and exact success differ: GPT-4o-mini made attacker-directed calls in 57% of attacked runs, while AgentDojo counted only 20% as successful, so success-based evaluation hides much of what a monitor must catch. Second, more attractive decoys raise coverage at a cost: detection rose from 17% of hijacks with honey-data alone to 47% with lure-described honey-tools, and lures absorbed many attacker actions before they reached real tools, but they also fired on up to 16% of clean runs, because a decoy that resembles normal work is no longer exclusive to attackers. Third, attacker knowledge limits coverage: a decoy-aware injection cut detection to 15-33%, although per-session honey-data still fired. Deception tripwires are a cheap monitor that adds no model calls, but their value depends on the workload and on how the decoys are described.

---


### 46. [SelfBlock: Self-Block Diffusion for Sequence Modeling](https://arxiv.org/abs/2612.36030)

**<font color=#1a73e8>作者：</font>** Jiuxiang Gu, Wenzhuo Xu, Jing Shi 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Block diffusion denoises tokens in parallel within each block and generates blocks in sequence. Many existing block diffusion language models condition noisy blocks on a clean prefix through dual-stream training and cache historical keys and values (KV) at each layer during generation. Self-Block Diffusion (SelfBlock) uses separate KV sources for nearby and distant history. A chunk-local context encoder processes unmasked tokens independently within each chunk, supplying KV for completed blocks in the current chunk and for the entire preceding chunk. While predicting masked tokens, the denoiser writes final-layer KV that all reader layers share when attending to distant chunks. These distant states can carry context from before the chunk that produced them. Both clean and noisy views traverse the backbone during training. Restricting clean attention to each chunk reduces the number of query-key pairs. The denoiser writes distant KV from randomly masked reference text during training, while generation reuses the KV computed just before each sampled block's final reveal. With the query, mask and other KV fixed, the upper bound on a head's response to replacing distant clean KV scales with the KV discrepancy and the attention mass on distant tokens. At a tight cache budget, SelfBlock retains more history and achieves lower held-out denoising loss, while the largest budgets favor BD3LM. These findings suggest that SelfBlock could make block diffusion more practical for long-context applications where cache memory limits how much prior text a model can retain.

---


### 47. [Safe, Age-Appropriate GenAI from the Perspectives of Platforms, Parents, and Children](https://arxiv.org/abs/2612.36039)

**<font color=#1a73e8>作者：</font>** Abhinaya S.B., Meghna Gupta, Anupam Das 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Children's use of generative AI is rapidly rising, driven by easy access to general-purpose chatbots, a growing ecosystem of child-specific GenAI apps, and increasing adoption of GenAI in educational contexts. However, parents have limited control over their children's consumption of AI content, with non-standardized parental controls across tools and vague content filters. We systematically study the GenAI parental control ecosystem, identify what aspects of children's GenAI interactions parents want to control, and how children's desires align or contrast with those of parents. We use "app walkthroughs" to analyze parental controls across 24 tools. Using these real-world controls as a seed, we design and conduct a survey (N=281) with parents and a co-operative inquiry session with 6-11 year old children (N=21) to understand their preferences toward GenAI parental controls. Our findings reveal gaps in current parental control capabilities and inform the design of more effective, caregiver- and child-aligned GenAI safety enforcement.

---


### 48. [Large Decision Model and JEV as Recommender System: A Diagnostic Perspective](https://arxiv.org/abs/2612.36042)

**<font color=#1a73e8>作者：</font>** Sheldon Yu, Junda Wu, Hanling Wang 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large Decision Models such as Jev have drawn wide attention for making choices: given a situation and a question, they return a probability for every allowed answer. This makes them natural rankers for recommender systems, but in practical recommendation pipelines, the choice of decision interface and input context can affect both ranking reliability and inference efficiency. We diagnose three Large Decision Models as zero-shot recommenders in sequential, conversational, and generative recommendation, comparing three ways of asking them against trained recommenders, text retrievers, and LLM prompting. Diagnostic experiments then vary item popularity, candidate order, context, item titles, and stated dislikes. On all three dialogue datasets, all three models outperform baselines, and they are fast because they read answer probabilities instead of generating text. They also break in clear ways: they rely on titles they already know, listwise choice favors the first candidate, and stated dislikes are recognized but only partly obeyed. Large Decision Models can already recommend and we show where to trust them and where not to.

---


### 49. [Image Keys and Values are Asymmetric in MLLM Text-to-Image Attention](https://arxiv.org/abs/2612.36056)

**<font color=#1a73e8>作者：</font>** Yiyang Liu, Qifan Wang, Dongfang Liu 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multimodal Large Language Models (MLLMs) integrate visual information via text-to-image (T2I) attention in the decoder. While recent studies identify various T2I attention phenomena, the underlying signals driving this attention remain underexplored. We investigate this through a structural analysis of image Key and Value representations, decomposing each into a visual prior and an instance-aware residual. This uncovers two Key-Value asymmetries: image Keys are generally prior-dominated while Values are residual-dominated; across layers, the residual grows in Values but fades in deep-layer Keys. A cross-distribution analysis further shows the Key prior is input-agnostic, retaining high similarity under extreme distributional shifts. This reveals a routing-content gap: deep layers carry rich instance-aware content in Values, yet route attention through Keys dominated by an input-agnostic prior. Notably, within the same model family, the larger model exhibits a greater instance-aware component in its image Keys, providing complementary support for residual amplification. We therefore propose Image Key Steering, a training-free approach that amplifies the instance-aware component of deep-layer image Keys. Across four MLLMs and ten benchmarks, Image Key Steering consistently improves base-model performance, with the largest gains on tasks requiring precise visual grounding.

---


### 50. [Mitigating Memorized Prior via Knowledge Retrieval Suppression in Vision-Language Models](https://arxiv.org/abs/2612.36063)

**<font color=#1a73e8>作者：</font>** Ding Zhang, Khai-Nguyen Nguyen, Yuyang Cheng 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language models (VLMs) are built on large language models (LLMs) and inherit their knowledge of the world. However, this memorized knowledge often overrides what the image shows: given a peacock with three legs, VLMs still answer two. Existing mitigation methods treat this as a vision problem, modifying the visual input or the attention to visual tokens. Yet, they barely reduce such errors. In this work, we show that VLMs can learn to follow the image from text alone, without seeing a single image during training. Our key finding is that the failure arises inside the language model: by blocking its access to the image layer by layer, we locate a band of middle layers, the knowledge retrieval (KR) region, where the answer switches to the memorized fact. Building on this finding, we introduce PriorFlat, a LoRA adapter that trains only the KR region on 160 synthetic text facts, teaching the model to trust the stated in-text evidence (e.g., "this eyeglass is made of wood") over its memory. Across three VLMs and five benchmarks, PriorFlat improves accuracy on images that contradict common knowledge in every setting, by up to 27.0%, while five existing methods change it by at most 2.23%. The gains extend to attribute types never seen in training (counts, colors, and sizes). Training the same adapter on non-KR regions is less effective. To our knowledge, PriorFlat is the first to reduce this failure through identification of KR region for each model and by light-weight text-only training exclusively within it to flatten answer probabilities in the absence of supporting image evidence, offering a new direction to mitigate knowledge-driven hallucination in VLMs.

---


> [!TIP]
> 当前位于：**1-50**（第 1/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：**1-50** | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-261](./part-06.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
