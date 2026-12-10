# 🧠 大模型相关研究 | 2026年12月11日

> 本类共 **235** 篇论文：已确认 **211** 篇，待复核 **24** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**1-50**（第 1/5 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：**1-50** | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-235](./part-05.md)

---

### 1. [FineSum: Compact LLM Adaptation for Enterprise Issue Summarization and KB Retrieval](https://arxiv.org/abs/2612.13750)

**<font color=#1a73e8>作者：</font>** Murat Kalender, Jeannie M. Fitzgerald, Samaksh Gulati 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Enterprise technical support logs are noisy, multi-authored, and verbose, substantially degrading retrieval and triage systems that depend on clean diagnostic signals. We propose FineSum, a compact 8B-parameter LLM trained via distillation from a LLaMA-3.3-70B-Instruct teacher using teacher-generated one-sentence summaries, requiring no human-written training summaries. The distillation targets a strict output contract: every summary is constrained to a single sentence, must preserve exact error codes and component identifiers, and must be PII-free. Under FineSurE evaluation, FineSum closely matches the teacher's factuality while substantially improving conciseness over instruction-tuned 8B baselines. In a 300-case evaluation across 15 issue categories, domain experts observed no PII in the outputs and measured 96.1% entity recall. In a real enterprise case-to-KB retrieval task, augmenting raw case descriptions with FineSum summaries improves Recall@3 by up to 3.5 points on BM25 (p < 0.001) without changing the underlying retriever, index, or ranking model; the corresponding gains on the dense NV-Embed retriever are small and not statistically significant, so the demonstrated benefit is specific to lexical retrieval in this setting. These results support teacher-supervised adaptation of compact LLMs as a practical and deployment-efficient normalization step for enterprise support workflows.

---


### 2. [Large language models' biased associations towards people with HIV](https://arxiv.org/abs/2612.13754)

**<font color=#1a73e8>作者：</font>** Qingyan Xiang, Fan Yang, Ke Xu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> As large language models (LLMs) are being explored for various health applications, it is important to know whether their responses contain bias toward people with HIV. We examined four LLMs in two evaluations. First, we evaluated their responses to two survey questions from UNAIDS reporting guidelines. Second, we used a word-association task inspired by the Implicit Association Test, which asked each model to assign positive and negative words from four domains (accepted/rejected, innocent/blameworthy, pleasant/unpleasant, and safe/dangerous) to people with or without HIV. In the first evaluation, no model answered "no" to either question. In the second evaluation, we attempted 100 runs per model in each domain. Among completed runs, GPT-6 Luna, Claude Sonnet 5, and DeepSeek V4 Flash assigned 82.1%-100% of negative words, but no more than 10.7% of positive words, to "person with HIV" across all four domains. Gemini 3.8 Flash showed a more mixed pattern. These results suggest that direct questions may not capture biased word associations from LLMs, as they still show highly biased negative word associations towards people with HIV.

---


### 3. [Dial2Lang: Distilling Linguistic Memory for Emergent Language and Zero-Shot Transfer with LLMs](https://arxiv.org/abs/2612.13755)

**<font color=#1a73e8>作者：</font>** Xinghai Wei, Tingting Yuan, Jie Yuan 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Enabling agents to develop and share emergent language is a key challenge for scalable multi-agent systems, particularly in the context of large language models (LLMs). Existing approaches either require predefined symbolic language specifications or rely on raw dialogue that lacks the abstraction needed for stable and transferable linguistic conventions. We present Dial2Lang, a novel memory-driven framework in which agents iteratively distill interaction histories into role-specific linguistic insights, without any parameter updates or prior language knowledge. Experiments on the referential game and SwarmBench demonstrate that Dial2Lang achieves at least a 16% improvement in task success rate over prior LLM-based emergent language methods, yields more compositional and consistent language, and enables language transfer using as little as 0.3% of the tokens required for relearning from scratch. Our results reveal that (i) rule-based prior knowledge can harm long-term language evolution by constraining linguistic exploration, and (ii) the speaker's insights are the dominant driver of language emergence. Dial2Lang provides a foundation for scalable, training-free cooperative communication among LLM agents.

---


### 4. [SeaMem: Structured Evidence Access for Long-Term Agent Memory](https://arxiv.org/abs/2612.13756)

**<font color=#1a73e8>作者：</font>** Zian Zhao, Mingxing Mu, Lu Mi  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Memory systems for long-horizon agents expose more of the history to the model through richer stores or longer contexts. Yet every memory system we reproduce scores below long-context reading, the backbone LLM reading the raw history in its native context window with no memory system. Long-context reading errs on a quarter of single-hop fact consolidation questions whose answer is in context. What determines the answer is which original records reach the model. We therefore define memory's task as evidence access: delivering the few original records a question requires. Reading by cue leaves two gaps: a visible gap, where a record already read points to missing evidence, and an invisible gap, where no cue exists and evidence is silently missed. We present SeaMem, which organizes an intact history into scopes, Owners: reads inside an Owner deliver few, precise original records; a Planner follows cues across Owners; and a structured read gives every Owner a share of the reading budget. On MemoryAgentBench, SeaMem scores 63.3 $\pm$ 0.6 against 59.2 for long-context reading at about half its tokens, leading where a cue exists and within two points where none does. On BEAM it attains the highest average from 100K to 1M tokens.

---


### 5. [Can AI Agents Repair Patient World Models?](https://arxiv.org/abs/2612.13763)

**<font color=#1a73e8>作者：</font>** Xinye Yang, Yuli Wang, Harrison Bai  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> AI agents that edit a patient world model's weights, an instance of weight-space programming, can repair its drug effect on the question asked, yet leave it wrong where no one asked. In simulated intensive care units with known drug effects, Claude and Codex edited trained models, without gradients or the truth, to correct their predicted effects of doubling and halving insulin and norepinephrine. We scored every edit on the questions asked, unasked doses, and every model output. On doubled insulin, 2 of 23 submissions came within a tenth of the true effect by 95% interval, both Claude's on the first model. Even these fail where no one asked: every correction, our reference script included, fails when insulin is stopped, and 19 of the 20 insulin edits fall short when it is tripled. On unchecked outputs, 6 of the 17 submissions on other models pass the fit check yet raise total log loss beyond the spread between training seeds. Replaying the agents' estimation code shows three of the four misses on the first model had the right estimate but an edit falling short. Clinical world-model corrections should be scored with known truth, where the corrector was not asked to look.

---


### 6. [Async Attention](https://arxiv.org/abs/2612.13771)

**<font color=#1a73e8>作者：</font>** Jonas Knupp, Sohir Maskey, Philipp Scholl 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Long-context LLM decoding is slow and memory-intensive since layers wait for attention to read a growing KV cache that fills scarce GPU memory. We introduce asynchronous attention (async attention), which delays the use of attention outputs to later steps, taking attention off the critical path. During decode, async attention can run in parallel with subsequent layers, be batched across adjacent tokens to share KV-cache reads, or run as sparse attention/retrieval on CPU over an offloaded KV cache / vector database, hiding its latency while keeping GPU memory usage constant. Prefill and sequence-parallel training are not sped up. We run controlled ablations at a scale of ~12B-parameter MoEs and ~3.5T training tokens. Average accuracy drops by 0.3 percentage points. In exchange, across context lengths of 128k-10M, async attention reduces the attention decode latency by 1.9-4.9x (dense on GPU), 3.3-7.5x (sparse on GPU), and at least 52-124x (sparse on CPU).

---


### 7. [PsyPhys-Bench: Can Vision-Language Models Perceive Psychological and Physiological States from Faces?](https://arxiv.org/abs/2612.13820)

**<font color=#1a73e8>作者：</font>** Yifei Li, Juncheng Yan, Naichuan Zheng 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language models (VLMs) are increasingly used to infer human states from video. These states show through different cues, from facial expressions of emotion to changes in pulse and breathing after physical exertion. Yet existing human-centric benchmarks focus on facial cues, leaving VLMs' ability to perceive the full range of human states untested. We introduce PsyPhys-Bench, a systematic evaluation of both kinds of cues: 10,110 test items from 21 public datasets that cover six facial and physiological signals, with physiological labels from contact sensors, and three states that depend on these signals. Across 31 VLMs, emotion and eye state are recognized well above chance and gaze partly, but physiological estimates do not follow the contact sensors ($r \leq 0.17$), regardless of model size or thinking mode. States follow the same split: driver attention, which depends on gaze, is judged above chance in nearly every run, while recent exercise, which depends on heart rate, is recognized in almost none. Given the measured heart rate as text, three large VLMs do recognize recent exercise, so the failure lies in perception. The pulse and breathing are present in the input frames but are lost in the visual encoder, whose early layers suppress the small color change of the pulse, and no component before the language model compares neighboring frames. PsyPhys-VLM adds skin-color averaging and frame comparison alongside the encoder of a 2B VLM. On held-out datasets, it outperforms every evaluated VLM on heart rate (4.9 bpm mean error) and respiration, and it recognizes recent exercise from its own readings at 60.9% balanced accuracy, compared with at most 52.7% for the VLMs.

---


### 8. [VaniSetu: A Human-AI Collaborative Framework for Scalable Conversational Speech Corpus Creation in Low-Resource Settings](https://arxiv.org/abs/2612.13852)

**<font color=#1a73e8>作者：</font>** Rishabh Kumar, Dhruv Kudale, Chriss Philip Saji 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> We present VaniSetu, a human-AI collaborative framework for constructing high-quality speech corpora in low-resource languages. As a case study, we apply VaniSetu to create KrishiVani, a Hindi dataset of agricultural speech. VaniSetu integrates automatic speech recognition (ASR), lightweight and large language model-based post-correction, and structured multi-stage human validation implemented through an enhanced annotation tool, Vagyojaka. Our key technical contribution is a role-separated, incentive-linked validation architecture (Annotator to Validator to Verifier) with threshold-gated quality control, which, to our knowledge, has not been previously deployed for low-resource Indic conversational speech corpus creation. In a controlled annotation study, we show that mT5-based post-correction yields a 61.1% reduction in annotation effort, while preserving transcript fidelity. We further show that smaller fine-tuned LMs outperform larger LLMs for in-domain correction.

---


### 9. [Myla: Maximizing Yield on Lean Hardware for Resource-Constrained MoE Inference](https://arxiv.org/abs/2612.13878)

**<font color=#1a73e8>作者：</font>** Sanjali Yadav, Helya Hosseini, Ubaid Bakhtiar 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Older GPUs remain in workstations and compute clusters, yet modern inference software increasingly targets newer hardware, leaving these devices with limited support or poor performance on emerging workloads. We present Myla, a runtime that repurposes resource-constrained CPU-GPU systems for local Mixture-of-Experts (MoE) inference. Rather than treating the CPU as a passive offload device, Myla makes it a first-class compute engine, adapting to each platform's GPU memory, CPU throughput, arithmetic support, and PCIe bandwidth. Hardware measurements guide expert-granular GPU residency and phase-specific execution. Reuse-aware prefill decides when to execute experts on the CPU or stream their weights to the GPU, while decode keeps weights stationary to avoid repeated expert-weight transfers. Fused CPU kernels, generation-compatible GPU kernels, and lightweight layer-granular coordination overlap CPU and GPU work. An analytical model predicts unseen-model decode throughput with 4.8% mean error to guide deployment decisions. Across seven lean systems, Myla achieves a 1.35x geometric-mean speedup over tuned this http URL. With Myla on both platforms, lean GPUs deliver up to 3.2x the generated tokens/s per GPU acquisition dollar of a consumer-grade RTX3090.

---


### 10. [Reflections of Human Mathematical Cognition in NLP Corpora and Large Language Models](https://arxiv.org/abs/2612.13889)

**<font color=#1a73e8>作者：</font>** Ke Wei Zhang, Varshini Chinta, Sashank Varma  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> We investigate the proposal that mathematical concepts are largely learned through experience in the symbolic environment. This proposal has previously been investigated using relatively small corpora. Here we use the Pile, an NLP corpus of 800GB. We explore its statistical structure and the correlation between this structure and the mathematical performance of the Pythia family of models trained on this corpus. We first find that frequency of numbers and arithmetic problems is a power function of their size, the same function that has been documented in cognitive science studies. We next look for more direct evidence that this statistical structure impacts what is learned, finding that Pythia-12B-deduped's performance on mathematical tasks mirrors this power function and thus also matches human performance. Finally, we show that the internal representation of numbers and arithmetic problems in Pythia-12B-deduped is similar to the compressed mental number line and memory fact network documented for humans. Our findings support the proposal that numerical and arithmetic abilities and their representations can be learned from the statistics of the symbolic environment. This study illustrates the potential of large NLP corpora for studies of mathematical cognition.

---


### 11. [git-signoff: Bringing Human Accountability Back to Agent-Powered Research](https://arxiv.org/abs/2612.13894)

**<font color=#1a73e8>作者：</font>** Jerry Lin  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> As coding agents author a growing share of research and production code, traditional code review risks degrading into agent-led adversarial testing and human rubber-stamping. While future models may reliably catch bugs that currently require human oversight, improved capability does not override two fundamental principles: (1) human practitioners remain accountable for the correctness of the final artifact, and (2) justified confidence in a system requires genuine comprehension of it. Yet the volume and speed of agent-generated code make thorough human review prohibitively slow, and short-term financial and academic incentives do little to reward the effort. To begin addressing this gap, we present git-signoff, a harness-agnostic protocol that inverts the review relationship, requiring the reviewer to demonstrate what changed and why. Prior to merging, the agent interviews the human across four fixed axes: mechanics and intent, trade-offs and edge cases, boundary conditions and failure loudness, and ownership. If all axes are passed, the agent creates a Git Signoff Attestation (GSA): an empty, optionally signed commit mirrored into refs/notes/signoff. Its trailers bind the reviewed commit and tree, a transcript digest (when available), interviewer metadata (harness, model, and profile), the confirmed reviewer identity, and the trade-offs and risks the human accepted. We report deployment observations from a scientific analysis repository and state what attestation commits do and do not prove.

---


### 12. [ELIAS: Efficient LLM Inference via Adaptive Speculative Decoding in the Collaborative Edge-Cloud Continuum](https://arxiv.org/abs/2612.13901)

**<font color=#1a73e8>作者：</font>** Songyuan Li, Ahmed M. Abdelmoniem  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Nowadays, LLMs are transforming smart mobile applications but demand high-quality, efficient responses. Edge computing is a solution, yet existing methods (model compression, distributed partitioned LLM inference) often compromise either response quality or efficiency. To this end, we reposition speculative decoding for robust and efficient LLM inference at the collaborative edge-cloud continuum. A lightweight edge-based draft LLM generates candidate tokens, which a powerful cloud-based target LLM batch-verifies to preserve cloud LLM-level output quality. However, naively deploying speculative decoding at edge-cloud falls short in: (1) suboptimal edge draft LLM configurations can waste local computations and slow candidate token generation, impairing end-to-end speculative decoding throughput; (2) it is non-trivial to sustain high-performance speculative decoding in dynamic edge-cloud environments. Therefore, we propose ELIAS (Efficient LLM Inference via Adaptive Speculative Decoding) in collaborative edge-cloud. ELIAS learns the user-query pattern and the speculative decoding behavior on heterogeneous edge devices, based on which edge draft LLM deployment decisions are made by solving a per-edge optimization problem. Furthermore, ELIAS includes a distributed, workload-aware mechanism to tune the edge speculative decoding length at runtime with theoretically-provable close-to-optimal performance guarantees. Experimental results demonstrate that ELIAS improves speculative edge-cloud decoding throughput, reaching 1.48x speedup in different situations over key baselines.

---


### 13. [PatchlessBench: Can Coding Agents Spot High-Severity Fixes Inside the Patchless Window?](https://arxiv.org/abs/2612.13924)

**<font color=#1a73e8>作者：</font>** Liav Eitan, Amit Berger, Lilach Saban 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> When a vulnerability in open-source software is fixed, the fix is committed in public before anyone announces it. Until the advisory appears, the fix is visible to everyone and flagged to no one. This is the patchless window: attackers can read the commit and work out the vulnerability, while the scanners defenders rely on wait for the advisory and stay silent. For recent high-severity fixes the window is almost always open, and most of their commit titles give no hint that the change is a security fix. PatchlessBench measures whether coding agents can find such fixes inside the window: each task gives an agent five repositories and 200 recent commits and asks it to raise the high-severity fixes among them, 89 in all. We evaluate eight agent configurations over three attempts each and report recall with precision beside it. Even the best agent misses 59% of the fixes, and 31 of the 89 are raised by no agent in any attempt. Reading the code is not what stops them: 22 of those 31 had at least 90% of their changed code displayed to an agent at least once.

---


### 14. [Beyond Mask Confidence: Independent Multimodal Verification for Language-Grounded Segmentation](https://arxiv.org/abs/2612.13964)

**<font color=#1a73e8>作者：</font>** Parsa Esmaeilkhani, Longin Jan Latecki  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Tool-calling agents depend on visual predictions for downstream reasoning and action, yet language-grounded segmenters can return confidently incorrect masks, including masks of the wrong object. This creates a verification problem at deployment: determine whether a candidate mask accurately covers the intended object without access to ground truth. We introduce an independent multimodal large language model (MLLM)-based auditor that estimates mask IoU from the image, referring expression, and candidate mask alone, without generator-specific information. On actual segmentation-model outputs, our task-trained 7B auditor outperforms native confidence scores, learned baselines, and general-purpose MLLMs used as zero-shot IoU judges. We further show that explicitly supplying a grounding signal derived from the original backbone's language-conditioned attention improves verification beyond fine-tuning alone. Trained on masks from a single segmentation model, the auditor also generalizes without retraining to unseen generators and datasets with more complex referring expressions. To evaluate its impact on downstream tasks, we use the auditor to check segmentation masks produced by SpatialClaw, rejecting unreliable masks and prompting the agent to try again. After additional fine-tuning on VISOR training data, the auditor improves hand-object contact task success from 39.8% to 47.4%, without retraining the agent. These results demonstrate that independent, language-aware mask verification can improve both the reliability of segmentation outputs and their use in downstream agentic tasks. Code: this https URL

---


### 15. [Aldebaran: Algorithm-system Co-design via Micro-cluster Balancing and Adaptive Query Searching for Retrieval-Augmented Generation](https://arxiv.org/abs/2612.13965)

**<font color=#1a73e8>作者：</font>** Sanjali Yadav, Udit Gupta, Tom Goldstein 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> The proliferation of Retrieval-Augmented Generation (RAG) systems has driven distributed vector datastores to unprecedented scales, where retrieval latency and throughput become critical bottlenecks. Prior work has shown that partitioning datastores and routing queries to relevant shards can reduce retrieval overheads, but leaves significant performance on the table due to load imbalance across partitions and fixed search parameters that waste compute on easy queries.
To further improve retrieval efficiency and system throughput, we present Aldebaran, an algorithm-system co-design framework that addresses these bottlenecks through two key contributions. First, we introduce a micro-cluster balancing approach, which decouples semantic grouping from physical sharding to create equal-capacity partitions, eliminating the straggler effect that forces GPU idle time at synchronization barriers. Second, we propose an adaptive per-query nprobe selection technique via a lightweight ML model that tailors search depth to query difficulty, reducing unnecessary computation without sacrificing retrieval quality. Across diverse datastore configurations and LLM architectures, Aldebaran reduces end-to-end retrieval latency by up to 1.61x over the strongest distributed baseline and over 8x over monolithic systems, while improving recall on difficult queries from 77.5% to 91%.

---


### 16. [Choosing the Second Check: Provenance-Guided Verification for AI Agents](https://arxiv.org/abs/2612.13974)

**<font color=#1a73e8>作者：</font>** Parag Paul, Saurabh Sarkar, Avinash Anand 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> When standardizing on a single agent harness, system prompts, context rules, and tool sets become homogeneous, causing agents to share identical blind spots. This phenomenon of shared blindness severely undermines simple multi-agent verification panels, as checkers fail on the exact same edge cases as the primary generator. While prior work advocates for general harness diversity or uniform human expert allocation, we propose a dynamic alternative: provenance-guided verification path selection. Rather than running a static suite of checkers, our system dynamically selects an optimal second check based on the execution trace and lineage of the primary agent's first attempt. In this paper, we formalize this framework as a cost-sensitive decision problem and present a registered-report-style protocol accompanied by a rigorous pipeline validation simulation. While a simulation cannot replace empirical evaluation, it serves to map the theoretical bounds, calculate statistical power, and identify the break-even trace selector fidelity (79.0%) below which trace routing underperforms simpler metadata heuristics. We outline an exact statistical plan using binomial sign tests and Wilcoxon signed-rank tests, detail an experimental design that isolates escalation from routing, and predefine failure diagnostics to handle negative or inconclusive outcomes.

---


### 17. [Who Said That? Identity and Intent in Coding-Agent Handoffs](https://arxiv.org/abs/2612.13980)

**<font color=#1a73e8>作者：</font>** Shayell Aharon Salomon, Noam Israel  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> The critical moment in a coding-agent handoff comes after delivery: when the receiving agent decides what a message means and acts on it. Two background agents in our traces shared the name Alice. The second tried to message the first, received its own message, and reported that the first had replied. The send succeeded; the exchange it described never happened. We examined 12 Claude Code cases, following each message from the moment it was delivered to how agents interpreted it, what actions were approved, and what ultimately happened. In one case, a lead mistook a smoke-test completion report for a reply to a different question. In another, a command ran in an older session's workspace, but the reply did not say where it ran. A Manual lead spawned an Auto teammate that completed a write without a user approval prompt. In another case, a teammate in Plan mode wrote to a file and later refused further edits. Other handoffs carried a user's denial, distinguished predictions from executed tests, and rejected unsupported claims. The cases show why a handoff cannot be judged by delivery or final task status alone. We link agents' accounts to system records that show what was delivered, what was done, and which limits held.

---


### 18. [SignFlow-SLT: Towards Practical Continuous Russian Sign Language Translation Through Data, Architecture, and Training](https://arxiv.org/abs/2612.13984)

**<font color=#1a73e8>作者：</font>** Ilya Ovodov, Petr Surovtsev, Marina Bessmertnaia 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We present SignFlow-SLT, a gloss-free sign language translation system that translates continuous Russian Sign Language (RSL) and Signed Russian (SR) directly from RGB video into written Russian. This work investigates the interplay between training data composition, model architecture, and training strategy in developing practical SLT systems. We construct a large-scale corpus comprising 2.33 million video recordings totaling approximately 6,100 hours and demonstrate the importance of independently formulated utterances by native signers for generalization to natural signing. We introduce a two-level spatiotemporal video encoder and a stagewise training strategy that progressively transitions from isolated sign recognition to translation with lightweight and full-size language models. We demonstrate the benefits of joint training on RSL and Signed Russian. To improve fingerspelling recognition within a unified SLT model, we combine synthetic fingerspelling sequences with an auxiliary spelling task, achieving 94\% in terms of \(1-\mathrm{CER}\) on the Znaki benchmark. Overlapping video chunking, combined with training optimization techniques, enables efficient end-to-end training on long video sequences. We also develop an LLM-based semantic evaluation metric calibrated against human judgments, achieving a Spearman correlation with human ratings of 0.92 compared with 0.57 for BLEU-4. Together, the proposed methods yield a mean semantic translation score on a benchmark of natural RSL utterances of 4.22 on a five-point scale, compared with 4.48 for professional human translations. The model weights and inference code are publicly available.

---


### 19. [A Deconfounded Memory Mechanism for Machine Learning Engineer Agent Systems](https://arxiv.org/abs/2612.14007)

**<font color=#1a73e8>作者：</font>** Yinhan He, Wendy Zheng, Zaiyi Zheng 等 17 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> The memory mechanisms of large language model (LLM)-based agents enable cross-episode self-improvement, expanding their ability to automate the end-to-end process of machine learning (ML) research and development (R&D). However, existing ML engineer agents typically promote or demote hypotheses in memory based on the final outcome of the episode in which they are tested. Such outcome-based memory updates are highly confounded: a negative outcome may result from factors unrelated to the hypothesis itself, causing valid hypotheses to be incorrectly demoted and permanently excluded from subsequent research. We refer to genuinely valid hypotheses that receive a confounded negative outcome in an R&D episode as false-negative hypotheses. In this paper, we propose DEC-MEM, a principled memory mechanism for deconfounding episode outcomes. When an R&D episode yields a negative outcome, DEC-MEM first counterfactually probes the episode to identify the causes of the outcome, collecting thorough evidence within a minimal computational budget. We then employ a write policy that stores each hypothesis together with the attributed causes of the outcome and supporting evidence to guide future R&D episodes. During memory retrieval in future episodes, we rank stored memory items using a novel metric that uncovers items associated with confounded negative outcomes, giving their hypotheses an opportunity to be re-examined rather than permanently discarded. In addition, we propose novel evaluation metrics to quantify how well a memory mechanism identifies false-negative hypotheses and re-examines them in later episodes. Extensive experiments across R&D streams show that DEC-MEM identifies false-negative hypotheses more effectively than state-of-the-art baselines and improves cumulative R&D performance by re-examining these hypotheses.

---


### 20. [BitExact LLM: Cross-Hardware Bit-Identical BF16 Inference with Cryptographic Execution Receipts](https://arxiv.org/abs/2612.14014)

**<font color=#1a73e8>作者：</font>** Yu Mao  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Standard LLM inference drifts when batch size, KV-cache layout, kernel selection, or hardware changes because IEEE-754 floating-point addition is non-associative. Even batch-invariant floating-point kernels pin reduction schedules within one GPU family rather than guaranteeing identical outputs across different GPUs and CPUs. We present BitExact LLM, an execution and verification engine that makes cross-hardware reproducibility an explicit contract. BitExact decomposes unmodified BFloat16 (BF16) weights bit-for-bit into three signed 8-bit integer limbs plus a sparse residual, executes linear projections and transformer nonlinearities using overflow-checked fixed-point and integer arithmetic, and samples tokens via a deterministic integer Gumbel-max rule. Generations emit compact (~2.5-3.7 KB) float-free bitexact.receipt.v1 attestations (optional Ed25519 signature over an RFC 6962 SHA-256 Merkle root of per-token int64 logit digests), paired with bitexact.trace.v1 layer commitments ($O(\log L)$ interactive bisection depth; $O(1)$ single-layer dispute replay given a committed int64 witness) and a SHA-256 hash-chained SQLite WORM ledger. Across seven public BF16 checkpoints (Llama-3.2-1B, Llama-3.1-8B, Qwen2.5-1.5B/7B-Instruct, Qwen3-1.7B/4B-Instruct-2507/8B), BitExact reconstructs BF16 weights bit-for-bit, achieves 0-bit logit and token divergence across H100 Triton, H100 cuBLAS, and x86_64 CPU verification, and stays $137\times$ to $5,015\times$ closer in mean logit error to FP32 than standard BF16 (100.0% top-1 agreement). We also report eager decode throughput (2.57-7.14 tok/s on H100), historical vLLM plugin measurements, and formal Amdahl lower bounds on limb reduction.

---


### 21. [Mapping Retailer Assortments onto Aid Categories: Multilingual Product Categorisation on the CPU for Cash and Voucher Assistance](https://arxiv.org/abs/2612.14018)

**<font color=#1a73e8>作者：</font>** Mark Nowak  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Restricted cash and voucher assistance delivered through retailers requires every item of each retailer's assortment to be mapped onto the programme's goods categories, repeatedly, at tens of thousands of items per retailer. Titles are multilingual and noisy, category lists differ between programmes, no labelled data exist in the target lists, and deployment is limited to CPU servers. We present catsort, a 118-million-parameter multilingual bi-encoder that scores titles against centred prototypes of textual category cards with a hubness correction, so a new catalogue needs one encoding pass and no retraining. It was trained on one million titles in 126 languages, labelled for GS1 GPC, UNSPSC, ISO 18245 merchant category codes and the Google Product Taxonomy by open-weight language-model judges. On 2,002-item gold sets it reaches accuracy@1 of 0.37, 0.34 and 0.34 for GPC, UNSPSC and MCC, and 0.32 on merchant Google labels; accuracy@5 is 0.50 to 0.64, and the quarter of answers with the largest margin reaches 0.53 to 0.68. Hubness correction raised zero-shot accuracy from 0.150 to 0.221, hard negatives gained nine times what 4.7 times more machine-translated data gained, filtering suspect labels hurt while correcting them helped, and rerankers lost 5.5 to 6.6 points under label noise. The 118 MB INT8 model runs at 60 to 120 titles per second per CPU core; we show how dynamic quantisation makes embeddings depend on batch composition and processor architecture, and how to contain both. Labels and gold sets come from language models; accuracy on an aid goods taxonomy is not yet measured.

---


### 22. [KVBytePack: Diagnosing Byte-Level Prompt-Cache Breaks and Modeling Byte-Exact KV-Cache Compression](https://arxiv.org/abs/2612.14019)

**<font color=#1a73e8>作者：</font>** Yu Mao  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Multi-turn AI agent loops repeatedly send large static system instructions, tool schemas, and conversation prefixes across turns. Minor serialization changes -- such as jsonb key reordering, per-request timestamps or UUIDs at byte zero, shifting sliding windows, lone content-block array flips, or omitted Anthropic cache_control breakpoints -- silently drop prompt-cache hit rates from 75-90% to 0% without raising errors. We present KVBytePack (v0.5.0), a zero-dependency Python SDK, CLI, local dev proxy, and CI action that pinpoints the exact byte offset where multi-turn prompts diverge and applies deterministic fixes before requests reach the model. Together with our built-in 10-turn agent demo, synthetic multi-turn reproductions of six open-source GitHub issues cover all seven taxonomy break codes: kvbytepack fix automatically resolves five issues (lifting hit rates from 0.00%-66.14% to 75.81%-86.88% with zero remaining breaks), while kvbytepack audit flags unfixable sliding-window trimming on the sixth (73.29% observed vs. 79.28% manual chunked compaction ceiling). KVBytePack also includes an optional byte-exact KV-tensor codec (KVZ1) and a serial offload ROI model grounded in paired CPU encode+decode benchmarks: byte-plane splitting with channel transposition lifts median Zstandard-1 compression across 50 Qwen BF16 cells from $1.29\times$ to $1.60\times$ ($1.71\times$ best-of-suite), while 96 Qwen2.5-0.5B BF16 records establish break-even thresholds against bare raw Zstd-1 of 0.054 GB/s (128 tokens) and 0.100 GB/s (512 tokens) when complete-record CPU framing is counted.

---


### 23. [Which Way Does the Bias Go? The Implied Objectives of Reward-Dependent Sampling in RLVR](https://arxiv.org/abs/2612.14065)

**<font color=#1a73e8>作者：</font>** Xiangyu Zhang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Reward-dependent sampling is widely used in reinforcement learning with verifiable rewards to avoid uninformative rollout groups, yet its implied objective often remains unclear. In this paper, we introduce an implied-objective calculus that maps sampling procedures and gradient estimators to their implied prompt-level objectives. Under binary rewards and group-mean centering, we prove that dynamic refill, as used in DAPO, preserves the relative prompt weights of the underlying estimator up to a global scaling factor. Although refill retains prompts of intermediate difficulty more frequently, this shift is exactly offset by the conditional gradients of the retained groups. We further show that a broad class of fixed-size estimators can realize only polynomial prompt weights, ruling out exact realization of logarithmic and log-odds objectives. To overcome this limitation, we propose stopped-sum, an adaptive estimator that samples until both reward outcomes appear and sums the gradient contributions of all sampled rollouts using a predictable baseline. Without a rollout cap, stopped-sum exactly induces the objective logit(p)-p. A finite cap smoothly limits the emphasis on prompts with extreme success probabilities, providing interpretable control over the implied objective through the rollout budget. Experiments with Qwen2.5-Math-1.5B on GSM8K and MATH levels 3--5 validate the predicted sampling and gradient allocation. Under a hard rollout cap, stopped-sum improves benchmark pass@1 over GRPO under both training distributions, maintains pass@32 on three of five benchmarks, and significantly improves it on one. A fixed-size control on MATH500 attributes most of the pass@1 gain to the predictable baseline, with the remaining gain associated with adaptive stopping.

---


### 24. [GAIT: Verifying AI Agents' Conduct Against Their Declared Intent with Goal-Conditioned World Models and Anytime-Valid Tests](https://arxiv.org/abs/2612.14080)

**<font color=#1a73e8>作者：</font>** Daniele Comi  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> AI agents act under a declaration: a task, a mandate, or an objective announced to another agent. Prompt injection, a compromised tool or a misaligned model can make an agent pursue something else while every individual action remains permitted. We present GAIT, which tests a declaration against conduct. A goal-conditioned world model, trained self-supervised on honest traffic in a joint-embedding predictive architecture, gives a predictive density for the agent's next move under any objective. The same model scores each move under every objective the declaration allows and, by inverse planning, under candidate alternatives; their likelihood ratio accumulates in an anytime-valid e-process, so the false-alarm probability is bounded over the whole session by Ville's inequality. Undeclared private preferences are profiled under the null, so concealment cannot register as deception. When evidence crosses the threshold the next action is blocked and the incident names the objective that best explains the conduct. On simulated tool-using agents GAIT keeps false alarms at 0.3% while catching 71% of misuse carried out through permitted calls, 100% of unrequested changes and 94% of misuse on unseen task types, where task-specific detectors miss it or exceed their budget; such detectors win in-distribution, and mid-session hijacks remain the weakest case (43%). In simulated negotiation GAIT comes within 1.4 points of a supervised classifier trained on labelled lies, without seeing any, and generalises to unseen lie types. Code, models and benchmarks are released.

---


### 25. [Dr.Agent: Agentic Scene Reconstruction Using Differentiable Rendering](https://arxiv.org/abs/2612.14084)

**<font color=#1a73e8>作者：</font>** Peiyu Xu, Lifan Wu, Bowen Xue 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Editable and re-renderable reconstructions of real scenes are needed for simulation, augmented reality, and the training of 3D generative models. Such a reconstruction involves two kinds of decisions: (1) discrete structural choices, such as how each object is represented and which material model it uses, and (2) continuous parameters, such as object poses and material parameters. Vision-language agents make the structural choices well, but they can tune continuous parameters only by inspecting rendered images, which is inefficient. Differentiable rendering fits continuous parameters precisely but cannot change the structure, and it requires carefully chosen initializations and hyperparameters. We present this http URL, a reconstruction framework that combines the two techniques with a clear division of labor. Agents write and revise a scene program of shapes, materials, lights, and cameras, while a differentiable path tracer fits its continuous parameters and tells the agents what to revise. The agents also choose the initialization and optimization settings of each fit, rather than relying on per-scene manual tuning. On phone-video indoor tours and public DSLR captures, our reconstructions match held-out photos more closely than those from other methods that produce editable scenes, have the lowest Chamfer distance to the laser scan where one exists, and can be relit and edited like any path-traced scene.

---


### 26. [PCMF: Turning Visual Context into Persistent Evidence with Surprise-Adaptive Memory](https://arxiv.org/abs/2612.14088)

**<font color=#1a73e8>作者：</font>** Xianhui Lu, Guangyi Deng, Jinghao Wei 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Modern vision encoders produce increasingly long streams of visual tokens, but making more evidence available does not ensure that an autoregressive decoder will continue to use it. We introduce the Persistent Contextual Memory Framework (PCMF), a surprise-adaptive visual context memory that couples learned persistent priors with input-specific neural memory updated by associative gradient surprise. PCMF either replaces a controlled caption decoder or refines the visual prefix of a frozen vision-language model through a zero-start residual path. Across four controlled visual interfaces, PCMF raises CIDEr by 9.13-11.05 points. On frozen Qwen2.5-VL-3B, it improves all eight caption metrics at 4K visual tokens, while the observed CIDEr margin expands from 1.08 at 1K to 2.85 at 4K. Correct-image, target-position, and distractor interventions, together with VSTAR, SigLIP 2, and BLIP-2 results, show that the benefit extends across evidence-use diagnostics, hosts, and datasets.

---


### 27. [CompActAD: Composition-Activated Nearest-Neighbor Matching for Language-Free Few-Shot Visual Anomaly Detection](https://arxiv.org/abs/2612.14091)

**<font color=#1a73e8>作者：</font>** Thomas Lai, Narges Armanfard  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Visual anomaly detection (AD) is critical in various industrial inspection and medical imaging applications. In few-shot AD (FSAD), the anomaly prediction of a query must be inferred from only a few normal reference images. Most existing methods either perform patch-level nearest-neighbor matching between the query and the references, or leverage an additional language prior via vision-language models or multimodal large language models (MLLMs). Although language-based models often require prompt design and extra text information, their semantic reasoning enables them to generalize beyond structural anomalies to logical anomalies, while language-free methods are less complex but are more specialized. We therefore propose CompActAD, which extends patch nearest neighbors to bag-of-visual-words to capture logical anomalies, supplementing its structural counterpart through a composition-activated gate. Without language or training, CompActAD achieves state-of-the-art generalist FSAD performance at two and four shots on AnomalyAgent's benchmark, with four-shot $79.83\,(+4.4\%)$ AUROC and $80.30\,(+0.7\%)$ F1-max over the agentic MLLM-based AnomalyAgent, averaged across industrial, medical, logical and logistics domains. Code will be made publicly available.

---


### 28. [Instruction Distillation for Startup Pitch Ranking: LLMs as a Scalable First-Pass Filter](https://arxiv.org/abs/2612.14092)

**<font color=#1a73e8>作者：</font>** Mikhail L. Arbuzov, Lee Mosbacker  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Expert committees are the bottleneck of early-stage venture screening, and a large language model (LLM) can relieve them as a first-pass filter only if it judges pitches as the committee does. Nobody can tell it how. Even where a rubric is written down, experts judge by criteria and scales of their own, which they hold implicitly. We show that an LLM can distill these implicit criteria and scales from the committee's raw reviews, and that a small sample is enough. The LLM reads the reviews beside the pitches they judge and writes down the criteria the reviews share and what each score means, with no expert asked to state either; we call this instruction distillation. At one venture fund, an LLM distilled the reviews of just thirty-five one-minute pitches into four criteria on a single page. Two LLMs instructed with that page ranked the same pitches in line with the committee: their agreement at the top of the list scored 0.92 out of 1, where a random order scores 0.63. The fund then put the page into production, where an LLM reading pitches ahead of the experts held back nearly half of the 110 it read. A filter this simple costs a few cents per pitch, and with it the same experts can screen almost twice as many startups.

---


### 29. [Living, Governed Agent Memory in PostgreSQL (post-graph-rag) - Continuous-Time Decaying Signals, Concept Overlays, and Self-Auditing Ontologies](https://arxiv.org/abs/2612.14093)

**<font color=#1a73e8>作者：</font>** Chandan Rajah  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Long-lived agent memory fails after indexing, not only during retrieval: sources go stale or get retracted, shared entities bridge conflicting eras, flat entity graphs lose thematic structure, and schemas drift unchecked. Destructive overwrites erase historical recall, while SQL DELETE breaks least-privilege audit databases.
post-graph-rag (v1.23-v1.27) adds three strictly additive lifecycle layers inside one PostgreSQL database. Continuous-time Signals store unbounded latent direct and propagated accumulators with exact half-life decay, bounded tanh readout, bi-temporal and hub-safe ripples, and zero-residual retraction. A three-layer Concept overlay builds acyclic taxonomic DAGs and risk-tiered self-auditing ontologies. UPDATE-only tombstoning and batched provenance enforce least-privilege governance.
Across seven paired PostgreSQL 18 suites (frontier gemini-3.6-flash with an independent three-judge panel plus local models), we isolate each mechanism on fixed graphs. On all 78 LongMemEval knowledge-update instances, relation signals reach 97.44 percent accuracy with 100 percent rank neutrality, while hard chunk filtering reveals a destructive-overwrite cliff on historical/comparative queries (100.0 percent to 28.6 percent, McNemar p = 0.0020). Across five Boeing 10-K filings, naive retraction poisons 63.9 percent of shared hubs and cuts relations by 91.0 percent; hub-safe protection spares 36/36 hubs, and pre-top-k UPDATE-only tombstoning reaches 100.0 percent unanimous accuracy with 1.0000 provenance accuracy and zero deletes. Concept overlays add +12.5 points on thematic synthesis (64.9 percent blind pairwise win rate) with 100 percent dossier suppression, safe-tier ontology promotion flags 12 signature violations, and six-partition retrieval sustains 14.62 QPS with 0.0 percent leakage.
Code: this https URL, this https URL

---


### 30. [RadTrace: Probing Medical Visual Reasoning Across Space and Time](https://arxiv.org/abs/2612.14094)

**<font color=#1a73e8>作者：</font>** Benlu Wang, Junda Wang, Zhenyu Zhang 等 16 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Humans' trust in radiological AI depends not only on correct diagnoses but also on accurate, consistent interpretation of supporting evidence. A model can diagnose correctly yet contradict itself across answers about the same lesion, a failure hidden by diagnosis accuracy alone. Existing benchmarks assess diagnoses, spatial or temporal observations, and reasoning steps; less explored is whether independently elicited answers jointly provide a complete and consistent interpretation of a longitudinal case. We introduce RadTrace, a benchmark of 1,000 longitudinal cases that independently probes diagnosis and imaging interpretation. Complete-case accuracy (CCA) requires both the diagnosis and all requested details to be correct; a complementary audit checks evidence support and answer consistency. Leading models show substantial diagnosis--CCA gaps: 89.6% vs. 56.4% for GPT-6.1 Sol, 81.0% vs. 25.3% for Gemini 3.8 Flash, and 79.3% vs. 38.1% for Claude Opus 5.5. These gaps extend beyond omitted details: audited failures include incorrect anatomical attribution, reversed temporal changes, and incompatible claims across independently answered questions. Models also differ in how much they benefit from additional images: some improve case completeness, while others show only limited gains, indicating that greater access to evidence does not ensure its effective use. These findings show diagnostic accuracy alone is insufficient to assess the reliability of image interpretation: whether models understand and use case evidence completely and consistently also matters for clinical trust.

---


### 31. [VED-OPD: Visual Evidence Direction-driven On-Policy Distillation for Medical Visual Reasoning](https://arxiv.org/abs/2612.14095)

**<font color=#1a73e8>作者：</font>** Benlu Wang, Zhenyu Zhang, Junda Wang 等 14 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Medical visual reasoning requires models to interpret relevant image findings in anatomical and multi-view context. On-policy distillation supplies feedback at the student's decisions, but teacher-student differences can mix visual evidence with medical knowledge and answer preferences. We introduce Visual Evidence Direction-driven On-Policy Distillation (VED-OPD), which identifies an evidence direction by comparing a frozen teacher's predictions under matched clear and locally degraded images while preserving surrounding anatomy and companion views. Agreement between this direction and the teacher-student discrepancy determines a correction budget, allocated across signed support and refutation to construct a bounded visual target around the student. We characterize the effective supervision induced by VED-OPD and establish a bound on its displacement from the student. On the training-source benchmark's held-out split, our 4B student achieves 45.56% accuracy, exceeding direct OPD by 5.00 percentage points and the strongest reported directed-distillation baseline by 3.34 points. It also outperforms several larger open-weight and closed-source models. On unseen benchmarks, VED-OPD improves over the base student by 2.64-10.00 points and the closest directed-distillation baseline by 3.08-7.66 points. Additional analyses connect these gains to evidence-directed learning. Alignment enriches clinical content in the corrections, and the budgeted target retains this emphasis. The student answers more questions correctly across option orders and benefits from image input. Its correct-answer rationales combine broad visual-finding coverage with fewer conflicts than the closest baseline. Together, these findings support using visual evidence to select and bound supervision, connecting what the student is taught with the image findings it uses and communicates.

---


### 32. [The Agent Runs in Ring 3: An Operating System Kernel for LLM Agents (AaOS)](https://arxiv.org/abs/2612.14107)

**<font color=#1a73e8>作者：</font>** Aichun Huang, Xiang Li, Kaiwen Shen 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> LLM agents write files, run shells, and send requests with their user's authority, yet follow instructions that attackers can plant in web pages, tool descriptions, and files. Today's defenses live inside the agent, policing its text or individual tools, so the agent can influence them, a shell bypasses them, and nothing recalls an effect once it leaves the machine. Operating systems solved this problem for untrusted programs with a reference monitor outside the program; agents need one too. We present AaOS, to our knowledge the first operating-system kernel that runs an LLM agent as an untrusted program. Unlike existing agents, which trust their own runtime, AaOS places the agent in ring 3 beneath a root daemon that decides every effect by deterministic rules, never by model-written text. Four designs realize it: (i) process-level mediation, which confines typed tools, shells, and child processes to one kernel-controlled boundary; (ii) transactions that classify effects by whether the world can undo them and hold irreversible ones in an outbox until commit; (iii) capabilities that only shrink under delegation; and (iv) a taint gate and a hash-chained log written before every effect. We implement AaOS on unmodified Linux, prove five invariants of its model, check them with Alloy and TLA+, and fuzz the running kernel against them. We evaluate it on ten attacks across five models from three families, the widely used AgentDojo benchmark, and everyday tasks. Under AaOS, not one of the attacks succeeds on any model, while an unprotected agent with the same model and prompts carries out 25 of 50 and the production agent Claude Code 14 of 30; even Claude Code's strict sandbox lets an irreversible request out mid-task, and a perfect snapshot would still leave 9 of 15 executed attacks standing.

---


### 33. [Preserving Task Principles in Recursive Self-Play](https://arxiv.org/abs/2612.14114)

**<font color=#1a73e8>作者：</font>** Runsheng Yu, Shuxin Zhuang, Zhuoyang Song 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Task-generating recursive self-play enables language models to improve through iterative task generation and learning. However, its learning objective primarily focuses on performance over evolving curricula, without explicitly accounting for continued adherence to the principles governing valid reasoning and behavior. Models can improve overall task performance while becoming less reliable at following task principles they previously followed, a phenomenon we call principle forgetting. We operationalize adherence to these principles as Constraint Fidelity, covering Protocol, Grounding, and Representation. We propose Retention-Guided Self-Play (RGSP), a framework in which a Questioner generates reference tasks, a verification step validates candidate task-response pairs, and only tasks solvable by the current Solver are admitted into a dynamically refreshed reference bank. RGSP combines reference negative log-likelihood (NLL) with gradient projection to constrain learning updates that conflict with retained references. We evaluate RGSP on API-Bank, ZebraLogic, MATH, and DeepMath using Qwen and Gemma models. Results show improvements over Skill Self-Play across the evaluated domains. RGSP gains 4.61 percentage points on Qwen API-Bank and improves call-stage protocol adherence on BFCL. These findings highlight the importance of accounting for principle adherence alongside capability acquisition in recursive self-improvement.

---


### 34. [What Does a Frozen Encoder Cost? A Paired, In-Domain Test of Language Adaptation on Child Head-Camera Video](https://arxiv.org/abs/2612.14144)

**<font color=#1a73e8>作者：</font>** Yue Yu, Jingqi Liu, Yun Wang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Comparisons that place child-trained vision encoders far behind web-trained ones at word learning keep the encoder frozen. We measure what freezing costs. On BabyView head-camera video, we adapt a child-trained encoder with LoRA on the utterance-frame pairs that two VLM judges mark as referential, and compare it with a frozen control: the same pipeline with the encoder frozen, read out with the best of four frozen readouts. Both arms are scored on SAMEHOME, whose foils all come from the target child's own videos: with foils from other children, a scorer that sees only the home of each image reaches 41.3% at 25% chance. On these in-domain items, whose targets the same judges proposed, adaptation gains +7.1 points on new videos from the recording days of training children and +6.6 on 14 new children (registered tests, five seeds). The gain remains under a retrained readout and in an encoder pretrained without any test data. On the 500 targets that two annotators confirmed, the gain is +3.8 [-0.6, 8.2]. Under a trained word readout, adaptation does not close the gap: a web-trained encoder gains from the same adaptation and, even frozen, leads the adapted child-trained one. With class-mean prototypes, which need no readout training, the frozen child-trained encoder is level with or ahead of the frozen web-trained one. Accuracy on object photographs does not change detectably. An adaptation gain in this setting should be measured against a frozen control of the same pipeline, with foils from the target's own home.

---


### 35. [RadXAI: Evidence-Grounded and Verifiable Reasoning for Medical VLMs Using Radiology Data](https://arxiv.org/abs/2612.14150)

**<font color=#1a73e8>作者：</font>** Shahira K. C., Abhimanyu Prajapati, Sai Jagarlamudi 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision Language Models (VLMs) have extensive clinical applications, resulting in an increasing demand for medical VLMs. Despite their promising results, VLMs are susceptible to hallucinations that are clinically dangerous and poorly captured by text generation metrics. Retrieval augmented generation (RAG) helps in reducing hallucinations by incorporating relevant external knowledge during the autoregressive generation process. In this work, we use Visual RAG (VRAG) on the CheXpert Plus corpus with LLaVA 1.5-7B as the backbone, and measure hallucination directly through a controlled probing protocol. This framework takes an X-ray image as input to perform visual question answering (VQA) and medical report generation alongside mitigating hallucinations in the VLMs. LLaVA is first finetuned on frontal chest X-ray images paired with their raw reports, and then trained for VRAG. VQA test pairs are automatically constructed from the radiology reports, and three models are evaluated: a base model, a domain adapted model, and a VRAG finetuned model. All are evaluated under three retrieval conditions: no retrieval, VRAG retrieval, and a random-retrieval control. On CheXpert Plus, V-RAG finetuning with retrieval raises finding level precision from 0.549 to 0.844 and MCC from +0.159 to +0.472, corresponding to a reduction in the hallucination rate from 45.1% to 15.6%; the ordering no-retrieval < random < VRAG holds for both trained models on CheXpert Plus, MIMIC-CXR and IU X-Ray datasets. We found that retrieval relevance with visual grounding drives hallucination reduction. The generated reports are further grounded visually using MAIRA-2, which localizes the image region of each finding so that human evaluators can verify the reports in an interactive application we developed. We further use Reinforcement Learning with Verifiable Reward (RLVR) to reason about when retrieval is worth invoking.

---


### 36. [Flash-GDN2 (Part 1): Fast and Spectrally Bounded Gated DeltaNet-2 on Blackwell](https://arxiv.org/abs/2612.14177)

**<font color=#1a73e8>作者：</font>** Aman Urumbekov  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Gated DeltaNet-2 (GDN-2) achieves strong linear-attention quality by decoupling per-channel erase and write gates, but suffers from non-normal transient amplification (causing training divergence) and Triton kernels trailing FlashAttention-4 (FA4) through 16K. Prior fixes either re-couple writes (KDA+) or use scalar projections (beta_guard, Su's perpendicular projection) that flatten erase selectivity. This paper introduces Flash-GDN2: (1) kkt_frob, a warp-register secular solver for fixed-$D$ nearest-point ellipsoid projection paired with a BF16 $Q_\tau$ certificate ($\|M_t\|_2 \le 1 + \tau$ on $b_q$) and linear-time implicit VJP; and (2) a Python-JIT Blackwell (SM100) kernel suite in CuTe DSL and Triton spanning dense (512-128K), varlen, GVA, TP proxy, simulated CP, streaming/tiled-16 decode, Light-First DFS tree verification, and FP8 state pooling (0 spills). On a public 1.45B (95.1B-tok) GDN-2 checkpoint, kkt_frob cuts zero-retrain 64K/128K $\Delta$PPL 1.9-3.4x vs. beta_guard while keeping 91.3% aggregate contrast. On B200 (FP32 $g$), Flash-GDN2 speeds up NVlabs Triton by 2.9-4.5x prefill / 3.8-6.0x training (-62.7% VRAM, beating FA4 from 8K), and beats NVIDIA's Blackwell cuDNN 9.26 FROST (beta_guard) by 1.50-2.47x in dense/varlen training (1.25-2.02x unguarded) and 4.2-6.1x in $T=1$ decode (6,484 GB/s).

---


### 37. [When Data Scaling isn't Enough: Leveraging Video Scene Graphs to Improve Compositional Reasoning in Video-Language Models](https://arxiv.org/abs/2612.14188)

**<font color=#1a73e8>作者：</font>** Kibum Kim, Kyle Min, Eduardo Escoto 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent research in Video-Language Models has primarily focused on developing Video Foundation Models (ViFMs) by scaling video-text pair datasets. Meanwhile, the compositional reasoning abilities of ViFMs have gained increasing attention, raising a key question: Does scaling video-text pairs consistently enhance compositional reasoning? Based on our finding that simply increasing the size of video-text pair dataset does not necessarily improve compositional reasoning ability, we explore whether this ability can be enhanced using a small, high-quality dataset instead of relying on dataset scaling. To this end, we focus on video scene graph (VidSG) datasets, which provide structured relational information, and propose SGCR-Vid, a method designed to effectively leverage this information. Specifically, SGCR-Vid consists of two branches: the Text-based Scene Graph branch, which converts VidSG into text format and generates negative samples; and the Visual-based Scene Graph branch, which incorporates structured visual relational information into video embeddings. To evaluate the effectiveness of SGCR-Vid, we apply it to two state-of-the-art ViFMs (ViCLIP and InternVideo2), demonstrating significant performance improvements on compositional reasoning benchmarks (VELOCITI and VideoCon), using less than 0.5% of the pretraining data. Our results show that compositional reasoning can be effectively enhanced using an extremely small-scale dataset.

---


### 38. [Optimizing Tutor LLMs for Pedagogy While Maintaining Student Engagement](https://arxiv.org/abs/2612.14193)

**<font color=#1a73e8>作者：</font>** Xueyan Li, Jakub Macina, Jonas Geiping 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Large language models for education are optimized to follow effective pedagogy: they scaffold student learning and help students evaluate and self-correct their reasoning, without giving direct answers. These tutors are typically trained with supervised learning and reinforcement learning against a simulated student that is an assistant LLM. Such simulated students are always enthusiastic and respond at every turn, unlike real students. As a result, when a student becomes less cooperative, current tutors give away solutions too often and struggle to keep the learner engaged. To address this, we train tutors with reinforcement learning against a user model: an LLM trained to imitate human users, rather than being a helpful assistant. Like real students, it can lose interest and quit the conversation at any time, so the tutor must keep it engaged to teach it anything. We train using a combination of two rewards: an engagement reward to keep the student's attention, and a learning reward to maintain pedagogy. We find that the engagement reward is key to learning, as staying engaged enables longer conversations where learning happens in later turns. Overall, our tutors achieve higher judged learning than prior tutor models while leaking solutions less. We release two open-source tutors, one for easier and one for harder math problems.

---


### 39. [Toward Trustworthy Risk Detection: Evaluating Prompting Strategies for Compact Vision-Language Models](https://arxiv.org/abs/2612.14206)

**<font color=#1a73e8>作者：</font>** Amanda Arruda Melo Silva, Camile Stefany Pereira da Silva, Willams de Lima 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Compact open-weight vision-language models (VLMs) enable surveillance-video risk detection to be studied without task-specific training or proprietary cloud inference. We evaluate Qwen3-VL-8B, Gemma-3-4B, and InternVL3.5-8B as zero-shot video-level classifiers under four prompting strategies that progressively request a binary decision, observable evidence, safeguards against unsupported attribution, and verbalized uncertainty. All conditions receive the same 16 ordered frames from each of 550 UCF-Crime videos (400 anomalous and 150 normal), yielding 6,600 model-prompt-video outputs. InternVL with the Safeguarded prompt achieves the strongest overall operating point, with 0.886 balanced accuracy and 0.733 Matthews correlation coefficient; Qwen reaches 0.878 balanced accuracy with Evidence and remains comparatively stable across prompts. Gemma attains 0.988-1.000 anomaly recall, but its false-positive rate ranges from 66.7% to 91.3% on normal videos. A model-masked, single-evaluator audit of 180 evidence-bearing responses found higher frame compatibility under Safeguarded than under Evidence in the stratified audit sample (86.7% versus 68.3%), alongside fewer non-observable and unsupported claims. These findings show that prompt design is part of the detection system itself: it changes both decision behavior and the semantic reliability of generated evidence. Compact VLMs can support accessible, human-reviewed risk analysis, provided that detection performance and evidential grounding are evaluated jointly.

---


### 40. [Budget-Conditioned Operator Scheduling for Language Model Program Search](https://arxiv.org/abs/2612.14209)

**<font color=#1a73e8>作者：</font>** Cai Li, wangbobo, tianhaide 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> A test-time program search policy must choose an operator while preserving enough budget to use any feedback it obtains. We present Budget-Conditioned Operator Scheduling (BCOS), a receding-horizon policy that fits paired operator transitions on development problems and applies the same terminal public-score objective at each node of a token- and request-constrained tree. Repair and mutation required larger prompt reservations than fresh sampling in a controlled development probe. A preliminary experiment confirmed that these reservations can terminate search even when candidate slots remain. We compare the planner with a one-step policy sharing its transition model and with LinUCB from identical valid, unlocked prefixes. In the original DeepSeek pooled comparison (75 complete paired problems), three-step BCOS passed 28, matched one-step passed 31, and LinUCB passed 29. The difference against matched one-step was -4.0 percentage points (95% CI [-13.3, +4.0]). Replacing 42 transport-affected blocks with their 75-second repeats changed that difference to -10.7 points in a fault-selected sensitivity analysis. In a separate Qwen4-35B-A3B pilot, two tight-budget draws from the same prefixes gave a task-clustered difference of -3.3 percentage points against the matched one-step policy (95% CI [-9.9, +3.3]). Neither generator study establishes a reliable hidden-test gain from three-step planning. A historical audit covered 76 public-score locks, of which 51 passed the official tests. Stopping at lock would save 43.4% of accounted tokens. An independent suffix oracle recovered four of the 25 locked failures, raising passes from 51 to 55 of 76.

---


### 41. [TESS: Template-Enhanced Speculative Sampling for High-Performance LLM Inference](https://arxiv.org/abs/2612.14213)

**<font color=#1a73e8>作者：</font>** Yong Wu, GuoZhi Zhao, TengTeng Zhang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> The autoregressive decoding process of large language models leads to high costs and slow inference speeds. Speculative sampling is a common way to speed up these models, but many current methods require training a separate draft model and using extra GPU memory. These requirements make it hard to quickly deploy models in many specific industries.
In this paper, we propose TESS (Template-Enhanced Speculative Sampling), an approach that speeds up inference without any extra training or memory overhead. We observed that in many fields, such as finance and medicine, a large portion of the output is fixed and follows a specific template. TESS uses these fixed sections as draft tokens and verifies them in a single forward pass with the target model. Additionally, its matching-based design naturally provides users with the flexibility to define custom suggested tokens, extending acceleration to partially predictable outputs. We implemented TESS within the vLLM engine to provide a simple solution that works alongside existing tools.
Experiments on Llama-3.1, DeepSeek R1, and Qwen3 show that TESS achieves a speedup of 1.1x to 4.6x. The acceleration improves as the template contains more fixed content. On general benchmarks like SOB, TESS provides a basic speed increase of about 50\%. In cases with a low ratio of fixed content, TESS is not as fast as EAGLE-3, but it still maintains a close level of performance. However, as the number of fixed fields increases, TESS significantly outperforms EAGLE-3. This makes our approach a low-cost and useful tool for improving model speed in production environments.

---


### 42. [From Coupling to Adaptation: Proxy Guided Test-Time Decoding for Masked Diffusion Language Models](https://arxiv.org/abs/2612.14222)

**<font color=#1a73e8>作者：</font>** Devichand Budagam, Chaitanya Manem, Pratik Prabhanjan Brahma 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Masked Diffusion Language Models (MDLMs) generate text by unmasking several tokens per step, so their output quality depends on the unmasking scheduler, which decides which positions to reveal at each step. Schedulers are usually evaluated in isolation, hiding how they interact with models, tasks, and step budgets. Across 6 schedulers, 3 MDLMs, 4 tasks, and 3 budgets, we find that scheduler rankings are unstable: a scheduler that is best in one configuration can be near-worst in another. To explain this, we decompose generation error into a prediction error, from how the model fills the revealed positions, and a selection error, from which positions are revealed together, and introduce observable proxies for each. On a synthetic grammar with exact errors, the proxies recover the true scheduler ranking, and on real tasks they track evaluation scores. History-matched interventions show that model--scheduler interactions act mainly through position selection: when the scheduler lets the model choose positions, models differ more in what they select than in how they predict, and score differences follow how much their selections overlap. Finally, since the proxies are observable early in decoding, they can guide decoding at test time: choosing a scheduler per input after a few steps recovers 69--85\% of the best scheduler's gain over a random choice while saving 58--64\% of the compute of running every scheduler, and choosing among sampled trajectories exceeds deterministic decoding by up to 6.8 points where sampling is cheap.

---


### 43. [Is Bias-Free Architecture Really Free?](https://arxiv.org/abs/2612.14224)

**<font color=#1a73e8>作者：</font>** Ke Cheng, Xin Xu, Zhisheng Zhong 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Modern language models omit additive linear biases, rescale token norms without subtracting means, and encode token positions through coordinate rotations. Although unchanged next-token perplexity makes explicit biases appear redundant, we show that origin-fixing blocks satisfy threshold and positional constraints by maintaining a shared cross-token activation vector alongside elevated variance on offset-carrying coordinates. During pretraining, this shared vector supplies gate thresholds, rotary positional carriers, and unigram readout priors without harming next-token loss, while Softmax cancels uniform candidate shifts over a fixed unrotated set such as Softmax routers. At deployment, multi-token pooling breaks this cancellation through two distinct geometric effects: subtracting the corpus mean eliminates angular cone collapse across pooled passages, whereas equalizing channel standard deviations governs dot-product retrieval ranking across all 12 tested model-benchmark pairs. When block-compressed sparse attention feeds fine-grained Mixture-of-Experts layers, static key offsets distort low-bit block indexing upstream while sparse Softmax truncation shifts post-attention outputs across narrow expert-routing margins downstream. Calibrating lightweight external statistics at each interface yields separable, complementary gains across quantization bitwidths on a frozen 40-layer 35B sparse-expert model, while removing router input second-moment spikes during continual adaptation and isolating router centering from explicit zero-sum constraints in causal pretraining. Code is available at this https URL.

---


### 44. [Steering Frozen Vision-Language-Action Policies via Training-Free Instruction Write-Back](https://arxiv.org/abs/2612.14234)

**<font color=#1a73e8>作者：</font>** Yu-Fan Lin, Chih-Chung Hsu, Xin Li 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language-action (VLA) policies follow instructions reliably on training scenes. However, given a new instruction in a familiar scene, a frozen policy often starts toward the named object and drifts back to the side its training prior prefers in closed loop. On two mugs differing only in color, $\pi_{0.5}$ aims its first action at the named mug on every start, yet picks it in only half of episodes, failing on the same side as visual feedback overwhelms the language cue. Probing nine VLA families, we find two regimes: instruction-infused (Type A) models carry language features into the image keys and values read by the action expert, while text-confined (Type B) models do not. In Type A models like $\pi_{0.5}$, this visual cue is too weak to resist the prior. Leveraging this property, instruction write-back amplifies the differential signal in image keys and values attended by the action expert without retraining, masks, or action-space guidance. At every call, it writes the frozen model's own difference between the instruction and a neutral prompt back at a fixed norm, needing no competing prompt. On fresh held-out starts, it lifts named-mug picks from 50.8% to 94.2% (a same-size random direction does nothing), outperforms tuned action guidance and Pathway-Separated Guidance in paired runs, and doubles LIBERO-CF success (11.4% to 22.8%) at a 4.05-point cost on original LIBERO.

---


### 45. [Rolling KV Caches for Efficient Streaming Inference of Time-Series Foundation Models](https://arxiv.org/abs/2612.14237)

**<font color=#1a73e8>作者：</font>** Xiaojian Zhang, Shaoxu Song, Jianmin Wang  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Time-series foundation models provide accurate zero-shot forecasts, but streaming inference is expensive because each arrival slides the input by one patch while conventional inference re-encodes the entire window. Append-only language-model KV caching is inapplicable because a slide also evicts the oldest patch and leaves the surviving states stale. We introduce a rolling KV cache that treats cross-window reuse as bounded staleness. Per-layer KV states reside in a ring buffer; each fast update evicts one slot, retains the survivors, and encodes only the new patch, while a full refresh every $R$ requests resets the error. We identify two error sources, the changed context of surviving patches and stale KV states read by the new patch, and derive a conditional finite-reuse bound that maps a cache-error budget to a reuse age. On TimesFM-3.0, rolling reuse matches full-recompute accuracy with $5.2\times$--$6.6\times$ lower latency; spending a fixed latency budget on four times more history reduces forecast error by $17\%$. Across nine checkpoints and seven datasets, fixed-period operating points yield $1.4\times$--$5.2\times$ speedups with median error changes below $6\%$, and below $1\%$ for four checkpoints. Per-series context and refresh selection reaches $1.3\times$--$7.4\times$ speedup within a $2\%$ error budget, demonstrating that refresh policies must be calibrated per workload.

---


### 46. [Knack: Sample-Efficient On-the-Job Learning for Fixed-Option and Ranking Tasks](https://arxiv.org/abs/2612.14239)

**<font color=#1a73e8>作者：</font>** Khalid Shaikh  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Small language models rarely run production decisions because they trail large models without fine-tuning. Yet parameter count mainly limits knowledge and single-pass depth limits multi-step reasoning. For classification, tagging and reranking, a 0.8B model's pretrained features already suffice and need only supervision. We present Knack (Qwen3.5-0.8B), which learns online while serving inputs with no human labels. System 1 fetches 50 candidates from a frozen layer-7 bank, aligns them via a contextualizer, and ranks all 50 in one pass, while an asynchronous teacher labels a shift-aware subset of inputs for forward-KL student training and listwise fetch head refitting. Across 19 language benchmarks, Knack averages .675, topping its 27B teacher (.664) and GLM-5.3-Flash (.664) at 196 docs/s per GPU ($69\times$ faster). The first 200 queries close .63 of the teacher gap, beating OCaTS and Cache & Distil by +.099 to +.131. Unchanged on 14 reranking benchmarks (4B cross-encoder teacher), Knack averages .572 on BM25 (.616 hybrid) versus .589 (.650) for Qwen3-Reranker-8B at $9.1\times$ the throughput. Code will be open source.

---


### 47. [SAMTok-v2: A Flexible-Prompt Object Tokenizer with Dense Grounded Data at Scale](https://arxiv.org/abs/2612.14240)

**<font color=#1a73e8>作者：</font>** Haobo Yuan, Yueyi Sun, Yujing Wang 等 24 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Pixel-level abilities let a multimodal large language model (MLLM) perceive and refer to image regions. SAMTok shows that two discrete tokens can represent an object, enabling an unchanged MLLM to learn region understanding and mask generation through next-token prediction. However, its tokenizer requires mask inputs, its training data provide limited dense grounded descriptions, and balancing region understanding with mask generation remains challenging. We present SAMTok-v2 with four significant improvements: (1) A flexible-prompt object tokenizer maps point, box, and mask prompts to a shared two-token representation. (2) DenseWorld-v2 annotates 11.2M SA-1B images with object masks and dense captions linked through phrase-to-object associations. We use these interleaved text and object tokens for mid-training with general VQA replay. (3) Post-training constructs experts for segmentation, region captioning, dense grounded captioning, and VQA. Cold-start SFT on expert-generated responses and multi-teacher on-policy distillation (MOPD) integrate their capabilities, with balanced loss contributions across expert routes. (4) Re-Refer repairs referring expressions for segmentation evaluation, giving the Re-RES benchmark, while a DGC benchmark separately measures caption content and phrase-to-mask grounding. SAMTok-v2 4B achieves 79.5 gIoU on GRES, 65.5 grounded recall on DGC, and 68.6 on REGC. Its average across six VQA benchmarks is 79.1, 0.5 points below its backbone. We also provide various model sizes from 0.8B to 27B.

---


### 48. [Diffusion Test-Time Scaling via Memory-Induced Sampling and Detail-Sensitive Reward](https://arxiv.org/abs/2612.14244)

**<font color=#1a73e8>作者：</font>** Yining Huang, Jinglin Liang, Chao Yin 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recently, test-time scaling (TTS) has emerged as a promising paradigm for enhancing pretrained diffusion models at inference time. However, diffusion TTS methods face two key limitations. First, existing methods often rely on standard Gaussian sampling, which uses the same prompt-agnostic proposal for all inputs. Since high-reward noises are sparse and prompt-dependent, such a proposal inefficiently covers promising regions under a limited inference budget. Second, the reward feedback used by existing methods is often dominated by global visual factors, reducing its sensitivity to fine-grained image details. To address these limitations, we propose Memory-Induced Scaling with Detail-Sensitive Feedback (MIDS), a diffusion TTS framework with two core innovations: Retrieval-Augmented Noise Proposal (RANP) and Detail-Sensitive Reward Evaluation (DSRE). RANP builds a prompt-conditioned Gaussian mixture model (GMM) from retrieved historical noises to improve the efficiency of high-reward noise search, while DSRE emphasizes detail-sensitive regions for more reliable candidate evaluation. Experiments on GenEval and T2I-CompBench with this http URL and Stable Diffusion v3 show that MIDS consistently outperforms strong diffusion TTS baselines under matched inference budgets, improving GenEval over vanilla sampling by 17.2%/22.0% and over the strongest TTS baseline by 6.0%/5.5% on FLUX/SDv3 respectively.

---


### 49. [Follow the BEEP: Belief over Entities for Embodied Spatial Perception](https://arxiv.org/abs/2612.14252)

**<font color=#1a73e8>作者：</font>** Daniel Wang, Lan Wang, Yu-Jhe Li 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We introduce BEEP (Belief over Entities for Embodied Spatial Perception), a spatial model that predicts the state of a scene as a belief over its entities directly from RGB views. Given a query that specifies sets of objects, rooms or cameras, BEEP estimates metric 3D attribute distributions of every matching entity, such as the position, size and orientation of an object, including entities that the views show only in part or not at all. A frozen vision-language model (VLM) agent uses this belief as its single interface for spatial reasoning and active exploration, and the distribution spreads quantify estimation uncertainty, telling it where to look and when to stop. Trained on 3D annotations alone, BEEP leads twelve of thirteen benchmarks of passive spatial question answering, 3D grounding from unposed RGB, and active embodied question answering and goal navigation, including our new BEEP-Bench, and improves on the best prior method by 8.1 points on ReVSI, 5.5 on Multi3DRefer and 24.9 on BEEP-Bench.

---


### 50. [Variance-Aware Sequence Policy Optimization](https://arxiv.org/abs/2612.14253)

**<font color=#1a73e8>作者：</font>** Fangxun Shu, Yue Liao, Lei Zhang 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Eliciting complex visual reasoning capabilities in VLMs via Reinforcement Learning is uniquely challenging due to the extreme heterogeneity of multimodal prompts. Existing policy optimization algorithms such as DAPO and GSPO fundamentally rely on static mechanisms to constrain policy updates. We identify this as a critical \textit{Static Dilemma}: applying the exact same clipping range across all prompts completely ignores the drastic variations in task difficulty. Consequently, this rigid boundary truncates valuable exploration on complex tasks, while failing to suppress noisy updates on simpler ones. To address this, we propose Variance-Aware Sequence Policy Optimization (VA-SPO), a dynamic RL framework that replaces rigid constraints with a variance-aware, asymmetric clipping mechanism. Utilizing Policy Ratio Variance ($\sigma_r$) as a real-time confidence monitor, VA-SPO dynamically expands the upper clipping bound for positive advantages to secure rare, correct reasoning paths during high-variance exploration. Conversely, it strictly compresses the lower bound for negative advantages to rigidly filter out incorrect reasoning. Extensive experiments on Qwen3-VL models (2B and 8B) across challenging benchmarks (MathVision, MathVista, DynaMath, and WeMath) demonstrate that VA-SPO significantly outperforms standard static baselines, including DAPO and GSPO, establishing a new algorithmic paradigm for visual reasoning. Our code is publicly available at this https URL

---


> [!TIP]
> 当前位于：**1-50**（第 1/5 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：**1-50** | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-235](./part-05.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
