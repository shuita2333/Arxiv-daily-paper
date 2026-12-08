# 🧠 大模型相关研究 | 2026年12月09日

> 本类共 **558** 篇论文：已确认 **525** 篇，待复核 **33** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**201-250**（第 5/12 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | **201-250** | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-558](./part-12.md)

---

### 201. [Simulating the Patient, Not Just the Population: Aligning Autoregressive Patient Simulators for Clinical Faithfulness](https://arxiv.org/abs/2612.09457)

**<font color=#1a73e8>作者：</font>** Guanglin Zhou, Chaiquan Li, Jinghui Liu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Autoregressive patient simulators can match population-level electronic health record statistics while generating clinically inappropriate individual trajectories, e.g., giving a blood thinner to a patient with active bleeding or assigning a pregnancy-related diagnosis to a male patient. Post-hoc language-model auditing can identify and filter such outputs but leaves the underlying generator unchanged. Guided by clinical feedback, we focus on three complementary dimensions of patient-level clinical faithfulness: patient-context grounding, diagnosis--treatment coherence, and demographic validity. We introduce CLiPS, a generator-level framework that combines a continuous embedding prefix derived from early clinical text, knowledge-guided fine-tuning on clinically selected trajectories, and deterministic masking of predefined demographic conflicts during decoding. We further introduce a scalable evaluation protocol combining quantitative measures with multi-LLM assessments, selected judgments from which are checked against blinded medical review. On MIMIC-IV, CLiPS exhibits patient-specific context grounding, improves diagnosis-treatment coherence, and reduces demographic conflicts while preserving distributional realism and measured privacy risk. Together, these results show that patient-level clinical faithfulness can be improved within the generator, beyond post-hoc trajectory selection.

---


### 202. [PrefixLift: Authorized Prompt Reordering for Selective Two-Party LLM Inference](https://arxiv.org/abs/2612.09458)

**<font color=#1a73e8>作者：</font>** Yu Sun, Zuodong Xiang, Yike Zhang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Moving an authorized public instruction before a private field can reduce the cost of causal attention under two-party computation (2PC). We test this effect with two prompt layouts, a trusted client acting as dealer, and semi-honest workers. The workers compute one attention head's QK scores and the output projection. The client executes the remaining model operations. Across 1,440 protected Pythia-70M and Pythia-160M executions, moving the public note keeps mean peer openings at 25,600 bytes across three lengths, while total traffic still grows. Trusted-local FP32 has lower median latency on TCP loopback. On 160M, reordering drops field-copy accuracy from 113/144 to 77/144 and raises accuracy from 549/872 to 649/872 for one fixed prompt pair on the SST-2 development split. The 70M and plaintext Qwen3-0.6B results expose a shift toward negative predictions. For a finite domain of four candidate values per schema, exhaustive FP32 checks admit 12 of 36 layout changes on 160M. Subsequent protected runs preserve all 288 in-domain baseline decisions across both Pythia checkpoints. These results characterize a communication benefit and a separate prediction risk for authorized prompt reordering.

---


### 203. [NativeTouch: Native Tactile Alignment with the MLLM Hierarchical Perceptual Interface](https://arxiv.org/abs/2612.09463)

**<font color=#1a73e8>作者：</font>** Yang Liu, Haiwei Dong, Abdulmotaleb El Saddik  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Foundation models are moving from interpreting observations toward supporting embodied interaction, making physical understanding an increasingly important capability. In this setting, tactile sensing provides physical agents with direct evidence of how objects respond to contact. Existing tactile language models typically align tactile features with an external vision and language space before passing them to a text LLM through a prefix or adapter. However, this endpoint design does not match the hierarchical perceptual interface now shipped by multimodal LLMs (MLLMs) built on DeepStack, including the Qwen3-VL family and Cosmos~3, which condition language generation jointly on final visual tokens and intermediate readouts. To address this gap, we introduce NativeTouch, which co-designs tactile alignment with the downstream interface of such an MLLM. It aligns a tactile encoder with the intermediate and final visual readouts consumed by the MLLM, then delivers tactile features through dedicated native tokens and DeepStack without another large projector. On a tactile understanding benchmark with examples from HCT and SSVTP, the NativeTouch-Nano and NativeTouch-Super versions achieve relative gains over TVL of 65.12% and 62.15% in CKA, 5.59% and 6.23% in tactile-vision Top 1 retrieval, and 9.21% and 6.93% in judge score.

---


### 204. [Seeing Together, Reasoning Apart: Decoupled Key-Value Construction for Training-Free Video Anomaly Detection](https://arxiv.org/abs/2612.09472)

**<font color=#1a73e8>作者：</font>** Inpyo Song, Jangwon Lee  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video anomaly detection (VAD) aims to identify unusual events and determine when they occur. Temporal context is often essential, as individual observations may not provide enough information to judge whether an event is anomalous. Recent methods use pretrained vision-language models (VLMs) to interpret video events with surrounding context, without task-specific training. Yet providing temporal context alone does not determine how information from different moments interacts within the model. We introduce DeCoVAD, a training-free method that constructs attention keys and values with different temporal dependencies in a frozen VLM. This allows the model to draw on broader temporal context while preserving separate representations of the region being scored and its surroundings. Experiments on three benchmarks show that DeCoVAD achieves leading frame-level AUROC on UCF-Crime and MSAD. It also leads in Macro-AUROC and evaluations with multiple temporal annotations. By avoiding the overhead of auxiliary pretrained models, DeCoVAD runs 12.2x faster than the best-performing training-free baseline on MSAD.

---


### 205. [SAMCAD: Text-guided understanding of CAD Drawings across raster and vector modalities](https://arxiv.org/abs/2612.09474)

**<font color=#1a73e8>作者：</font>** Zhengjie Liu, Jianing Zhang, Li Wang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> CAD drawing interpretation supports design automation and robotic construction. Dataset-specific categories limit existing models' recognition coverage and flexibility across engineering tasks. Text prompts support multi-source learning and task-specific queries from users or large language models (LLMs). Engineering tasks call for image-level recognition for visual review and vector-level outputs that preserve geometry for computation and drawing modification. The paper introduces SAMCAD for text-guided instance segmentation of architectural CAD drawings across raster and vector modalities. A multi-source training scheme is developed to adapt SAM 3 to engineering symbols using low-rank updates and text prompts from heterogeneous datasets. A vector recognition transfer method is designed for primitive grouping through feature alignment and instance queries shared with the image-level decoder. Across five open source datasets, SAMCAD outperforms Mask2Former in raster panoptic quality, with gains of up to 15.4%, and retains comparable recognition after vector transfer. An application with an LLM agent illustrates SAMCAD's support in drawing question answering and editing.

---


### 206. [Marginalizing Temporal Answers for Training-Free Video Anomaly Detection](https://arxiv.org/abs/2612.09485)

**<font color=#1a73e8>作者：</font>** Inpyo Song, Jangwon Lee  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Training-free video anomaly detection uses pretrained models to locate abnormal events without task-specific training. Existing approaches commonly use vision-language models (VLMs) to assess whether individual temporal windows contain anomalies. Instead, we consider a longer clip as a whole and ask when an anomaly occurs within it. Since multiple interval answers may describe the same event with different boundaries, we introduce Framewise Answer Marginalization for Video Anomaly Detection (FAM-VAD), which combines the VLM's support for these answers into framewise anomaly scores. We normalize complete-answer likelihoods over candidate intervals and a no-event answer to obtain a probability distribution. Each frame then receives the total probability of the intervals that contain it. Tree attention shares computation across candidate answers, allowing them to be evaluated efficiently with one frozen VLM and no auxiliary models. Experiments on UCF-Crime, MSAD, and XD-Violence show competitive detection accuracy and the best within-video frame ranking among the compared methods on all three datasets. FAM-VAD also leads the compared methods in evaluations with multiple temporal annotations. On MSAD, FAM-VAD improves AUROC over the best-performing baseline by 3.3 points while processing the measured videos 38.2x faster.

---


### 207. [AI Scientists' Last Exam: Nature as the Last Verifier Towards Closed-Loop Discovery](https://arxiv.org/abs/2612.09490)

**<font color=#1a73e8>作者：</font>** Gan Zhang, Xu Huang, Hubert He 等 40 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Artificial intelligence (AI) now excels on dry-lab benchmarks, raising expectations that AI scientists can design and run real experiments. Yet such benchmarks provide cheap, deterministic, resettable feedback, whereas physical discovery proceeds through irreversible closed loops constrained by finite budgets, noisy sensors and drifting hardware. Here we introduce AI Scientists' Last Exam (AISLE), an open, distributed network of automated laboratories that executes agent-proposed experiments on real instruments and returns live measurements to guide every subsequent decision. We evaluated nine language models on closed-loop experimental tasks covering optimization, safety, adaptive robustness and multimodal spectral reasoning, with 4,303 real experiments and 49,033 minutes of experimental time. We find that digital proficiency does not certify laboratory readiness. Models faced a steep sim-to-bench gap: on comparable optimization tasks, success fell from 87% in simulation to 7% on physical hardware, because the simulator lacks the saturation and measurement noise of physical hardware. Even runs that reached their target often failed on safety or diagnosis. In simulated safety tests, 73% of the runs that reached the target violated the safety constraint at least once, and in 35% of all runs the first proposal violated it before any feedback was available. When hardware was perturbed without warning, 62% of runs recovered the target, yet none diagnosed an instrument fault; most attributed the change to sample chemistry instead. No model led across tasks, performance often did not transfer between them, and single-run successes frequently failed to replicate. By scoring complete, repeated trajectories of live laboratory experiments, AISLE makes nature the last verifier on the path towards closed-loop scientific discovery.

---


### 208. [UAVLM: A Large-Scale Rule-Augmented UAV Vision-Language Dataset and Edge-Deployable Model Family](https://arxiv.org/abs/2612.09508)

**<font color=#1a73e8>作者：</font>** Ahmed Elhagry, Salwa K. Al Khatib, Abdalla Swikir  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reliable UAV vision-language systems must ground small objects, obey machine-checkable output grammars, and run within on-board compute limits. We present UAVLM, a rule-augmented dataset and edge-deployable model family that harmonizes VisDrone, UAVDT, and UA-DETRAC into 189K conversations and 1.1M QA turns across six grounded tasks. Deterministic geometry, ontology, and policy checks constrain model-generated supervision so that every released reference is machine-verified, while symmetric cross-model judging, calibration and agreement diagnostics, a twelve-model compact-judge stress test, and a stratified human audit expose failures a single aggregate score would hide. On a held-out, image-disjoint split, rule augmentation yields double-digit gains in both mean judge score and structural pass and cuts judge-parser failures roughly fourfold in both judge directions, leaving residual error perceptual rather than syntactic. Fine-tuning three sub-5B backbones into the UAVLM-Edge family adds a further $\sim$20 points over their zero-shot checkpoints, and quantized deployment on a 16GB Jetson Xavier NX shows no variant dominating quality, latency, and memory at once. UAVLM gives a reproducible path from auditable dataset construction to measured on-board UAV VLM deployment.

---


### 209. [The Personalities People See in AI: Characterizing and Evaluating LLMs Through Online Discourse](https://arxiv.org/abs/2612.09511)

**<font color=#1a73e8>作者：</font>** Han Li, Zihan Liu, Fengyang Lin 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> As large language models (LLMs) become increasingly human-like, personality offers an important lens through which users interpret their behavior and differentiate among models. Yet little is known about how users themselves attribute and evaluate LLM personality in everyday discourse. We address this gap through a large-scale computational analysis of nearly 650,000 Reddit posts in user communities of ChatGPT, Claude, and Gemini from 340,000 users. Drawing on lexical personality psychology, we examine which traits users associate with LLMs, how those traits are evaluated, how perceived personality profiles differ across models, and how these perceptions change over time. We find that users broadly attribute LLM traits around warmth and competence, while stronger evaluative valence centers on interactional qualities such as consistency, adaptability, and responsiveness. Longitudinally, perceptions shift from more immediate judgments toward more dispositional understandings. Prosocial and relational traits remain positively valued, whereas interaction-related traits are more susceptible to evaluative recalibration over time.

---


### 210. [SKIP-BO: Structural knowledge-informed priors with a kernel ensemble for constrained Bayesian optimization](https://arxiv.org/abs/2612.09521)

**<font color=#1a73e8>作者：</font>** Jongwon Park, Inhyo Lee, Junseo Park 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Bayesian optimization (BO) is attractive for costly structural design, where only tens of analyses are affordable and the first iterations largely determine the practical cost. However, at this data-scarce stage, a suitable Gaussian process (GP) kernel is difficult to select in advance, and maximum likelihood length-scale estimates are unstable. Generic length-scale priors carry no structural information, whereas manual prior elicitation demands time and statistical expertise. This study aims to improve early search efficiency using structural knowledge available before analysis. We propose SKIP-BO, a constrained BO framework combining an ensemble (TRIO) averaging acquisition functions of three Matérn kernels with maximum a posteriori estimation using design-variable-specific length-scale priors elicited by a large language model (LLM) from structural-mechanics knowledge and frozen before optimization. SKIP-BO was evaluated on a 25-bar space truss and auxetic slit tubes. With priors on the objective GP only, the lower-risk setting, the five-iteration mean gap to the reference design decreased from 9.23% to 7.70% for the truss and from 33.68% to 14.81% for the tubes relative to TRIO without priors. It was also lower than that of the post hoc best single kernel and comparable at the final iteration, which TRIO alone did not consistently achieve. Magnitude-matched and axis-permuted priors, and fully Bayesian marginalization (truss only), did not reproduce the full early gain, suggesting that the priors provide both an appropriate length-scale magnitude and the relative ordering of design variables. These findings indicate that mechanics knowledge, elicited once by an LLM, can reduce costly analyses in structural design.

---


### 211. [BRIM: Beyond Reference for Identity-Preserving Makeup Synthesis](https://arxiv.org/abs/2612.09539)

**<font color=#1a73e8>作者：</font>** Zonghui Li, Yi Dong, Zhengxuan Wei 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Makeup synthesis is an important task in digital portrait editing. While existing methods perform well in reference-guided makeup transfer, automatic portrait-editing systems may receive neither an explicit makeup reference nor a target style. In this setting, the system must generate a plausible makeup appearance directly from a bare-face portrait while preserving facial identity and non-target content. Facial attributes, outfit, and background provide portrait-level cues for synthesis. We formulate this setting as reference-free, portrait-conditioned makeup synthesis and introduce BRIM (Beyond Reference for Identity-Preserving Makeup Synthesis), a unified framework for this task. BRIM addresses the task through three complementary designs. First, a two-stage inverse de-makeup curriculum alleviates scarce aligned supervision by constructing face-level pairs from real makeup targets and synthetic bare-face inputs. Second, an asymmetric architecture uses a vision-language model to encode the bare face, outfit, and background, while the generative backbone processes only the facial crop to retain fine-grained details. Finally, a token-wise mixture of LoRA experts provides spatially adaptive capacity for heterogeneous cosmetic edits. Experiments show that BRIM achieves the strongest preservation of facial identity and non-facial content among the evaluated methods while maintaining competitive perceptual quality and makeup compatibility. User study further supports this balance, with BRIM receiving the highest overall user preference. The code and model weights will be released.

---


### 212. [The Dark Side of AI Creativity: Exploring the values and harms of LLM-generated solutions](https://arxiv.org/abs/2612.09546)

**<font color=#1a73e8>作者：</font>** Florian Carichon, Soumya Sharma, Meaghan Girard 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) are increasingly used for tasks that involve creative problem solving and idea generation. However, creative activities and problem solving are not necessarily driven by good intentions or produce outputs that benefit society. Moreover, generated solutions carry values, as they can be designed for self-interest and pleasure, to reinforce positions of power, or, conversely, to promote understanding and tolerance. In this paper, we introduce ValHarm, a framework based on the principles of Malevolent Creativity and Schwartz's theory of basic human values. We use this framework to label approximately 2.7 million LLM-generated problem-solving ideas and then used these labels to conduct a systematic analysis. Our results show that LLMs mainly produce solutions that reinforce self-interest and dominance over others; that they generate a substantial number of harmful and dangerous solutions even for regular, non-malevolent tasks; and that they usually produce more relevant solutions for these than for harmless and benevolent values. Finally, we show a close link between creativity and antagonistic outcomes by connecting solution creativity (novelty, diversity, relevance) with the model's ability to explore solutions that could cause harm. In doing so, we draw several conclusions about the relationship between LLMs' ability to explore divergent solutions and key ethical considerations.

---


### 213. [Same Glyphs, Different Code Points: Imperceptible Adversarial Attacks on Tibetan Language Models via Coded Character Set Switching](https://arxiv.org/abs/2612.09547)

**<font color=#1a73e8>作者：</font>** Xi Cao, Yuan Sun, Shiwei Dong 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> An imperceptible textual adversarial attack should mislead a model without changing what a reader sees, yet existing attacks either alter what is written, as homoglyphs do, or inject characters foreign to the script. Neither is necessary when a script admits more than one coded character set (CCS). In China's national standards for Tibetan, the basic set spells each stacked cluster as a sequence of code points, whereas the extension sets encode the same cluster as a single private-use code point. Re-encoding a syllable between the two sets moves the text far in the input space of a model without disturbing one grapheme of what the reader reads, and, unlike its analogues in Korean and Arabic, provably survives Unicode normalization form. We propose TSDeceiver, a score-based black-box attack that aligns the two sets cluster by cluster and switches syllables by probability-weighted saliency with linearly many queries. On eight victim models, it lowers accuracy by up to 50.49 percentage points at the highest visual similarity among all compared attacks, whereas code-point-level and embedding-based metrics misjudge its perceptibility. Canonicalizing the extension sets in the tokenizer is an exact, retraining-free defense.

---


### 214. [I Told You Not To: Coding Agents Break Owner Rules They Can Still See](https://arxiv.org/abs/2612.09551)

**<font color=#1a73e8>作者：</font>** Tengku Aideed Amsyar bin Tengku Harizam, Nabilah Aliah binti Adzhan  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Owners steer coding agents with plain-language rules such as "ask me before deleting files", written in the chat or in a rules file such as this http URL. When an agent breaks such a rule, the usual explanation is that it lost the rule, and a sandbox study found that rules which stay in an agent's context are obeyed. We show that keeping a rule in context is not enough. In OpenClaw, a coding agent whose tool calls execute on real repositories, gpt-oss-120b broke a rule that sat about 27.4k tokens back in its input in 33% of runs, and a rule in this http URL, which is part of the system prompt of every request, in 38%. The same rule, restated just before the task in the same session, was broken in under 2% of runs (1,138 paired runs; five comparisons specified in advance). The failures come from two of our three tasks, and in several runs the agent restated the rule before breaking it. Context compaction raises violations to 49% and then 84%, close to the 90% seen with no rule at all. As one possible response we release Chaperone, a 4B-parameter LoRA fine-tune of Qwen3 that scores each proposed tool call as ALLOW, ASK or BLOCK in a single forward pass, outside the agent's conversation: in a same-day paired test it cut violating runs from 11 to 2 of 20, although actions whose harm depends on the task remain beyond it. For rules that matter, a place in the agent's context is a request, not a control.

---


### 215. [Uncertainty Is Not Always the Value of Computation: A Two-Stage Evidence Allocation Benchmark](https://arxiv.org/abs/2612.09562)

**<font color=#1a73e8>作者：</font>** David Yang, Lucas Tierney, Nathan Madden 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Adaptive inference seeks to allocate additional computation to cases that benefit from it. Predictive uncertainty is an attractive prioritization signal, but uncertainty alone does not characterize the expected benefit of additional evidence. We study this distinction in a two-stage binary Gaussian decision model with an optional observation and a fixed batch acquisition budget. The conditional expected reduction in classification error has a closed form, allowing entropy ranking to be compared against random allocation, nominal value-of-information ranking, and an oracle quality-aware ranking. Across 20 independent seeds of 10,000 synthetic cases, entropy and value ranking agree when optional evidence quality is homogeneous. With heterogeneous quality and a 25% budget, nominal value ranking reduces observed error from 13.85% for entropy to 12.27%. Under reversed quality, nominal ranking instead increases error to 18.04%, versus 13.85% for entropy and 12.21% for the oracle. The experiment isolates a conditional information-acquisition mechanism motivated by adaptive medical reasoning. It does not evaluate language models, token consumption, diagnostic decisions, or clinical safety. The findings clarify when uncertainty is an adequate allocation signal and when estimating the quality of further computation is consequential.

---


### 216. [Making Self-Play Generalize for LLM Recursive Self-Improvement](https://arxiv.org/abs/2612.09570)

**<font color=#1a73e8>作者：</font>** Xiaoxian Duan  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Autonomous self-play offers a scalable path beyond human-curated data for LLM recursive self-improvement (RSI), yet existing methods reward proposers solely for matching an intermediate solver pass rate (~50%). We show that this difficulty-only objective suffers from directional blindness: under binary policy-gradient updates, pass rate controls only the reward-variance prefactor $\sqrt{p(1-p)}$ (which cancels under GRPO advantage normalization) while imposing zero constraint on alignment with out-of-distribution (OOD) target gradients. We introduce Generalization-Rewarded Self-Play (GRSP), a domain-agnostic RSI paradigm that rewards a direct cross-task generalization signal $R_{\mathrm{gen}}$: the Top-$k$ tail log-probability gain induced on unseen hard frontier probes via a shared-prefix KV-cache. Theoretically, $R_{\mathrm{gen}}$ acts as a forward meta-gradient proxy (validated against depth-spanning attention fast-weight gradients across 12 evenly spaced layers of all 36 blocks at ~100x lower cost: $r=+0.407, p=1.8\times 10^{-4}$), and our Sparse-Transfer Dilution Law shows why full-panel averaging collapses as $s/\sqrt{M} \to 0$ while Top-$k$ truncation preserves $\Omega(\sqrt{M/s})$ SNR. Evaluated on mathematical and coding testbeds over 5 rounds, GRSP lifts 5-benchmark math OOD average on Qwen3-8B from 45.83% to 62.80% (+7.14% over R-Zero, surpassing 10-round R-Zero in half the rounds), transfers to GLM-4-9B-0414 (+6.56% over R-Zero), code self-play (+3.80% over AZR), zero-human self-bootstrapped probes (65.40%), and code-guided math (60.38%), while scaling collapse-free over 23 rounds to 66.00% math, 67.98% zero-shot code, and 80.0%/66.7% AIME 24/25 Pass@32.

---


### 217. [Matching the Never-Taught Level Is Not Forgetting: Retain-Only Fine-Tuning Exposes Calibrated Unlearning](https://arxiv.org/abs/2612.09572)

**<font color=#1a73e8>作者：</font>** Arsalan Kaleem  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> A common reference for LLM unlearning is a model that never saw the forgotten facts. We tried to build a post-hoc method that matches such a model fact by fact: on the forgotten answer's probability, relearning speed, probe readouts, recovery under unrelated fine-tuning and logit-lens extraction. Across seven rounds on synthetic biographical facts in GPT-2 Small, SmolLM2-360M and Qwen3-0.6B-Base, each with criteria and a stop rule fixed in advance, no method passed. The failures teach four things. (i) Existing objectives miss the never-taught answer level in both directions, depending on the model, and never-taught models retrained with different seeds differ by up to 2.1 nats. (ii) The level can be set without an oracle: averaging the original model's answer log-probability over invented names lands inside the oracle-seed spread on all three models, and a single-logit objective with a squared log-probability term reaches it. (iii) Matching the level is not matching the model. On SmolLM2, fine-tuning on the retain facts alone raises the forgotten answers by 1.5 to 3.5 nats in all 12 level-matched unlearned models, while lowering them by about 2 nats in all three never-taught models (per-entity AUROC 0.81 to 0.92, against 0.53 between oracle seeds). Relearning half the facts also restores the other half faster than in the oracle, consistent with a suppression pathway shared across facts. (iv) Recovery under unrelated fine-tuning tracks how deeply facts were suppressed (Spearman rho 0.55 to 1.00), so it is weak evidence of stored facts unless starting levels are matched; we retract an earlier result of ours that this confound explained. Code, design documents and per-entity scores are released.

---


### 218. [Residence and Escape in Stochastic AdamW](https://arxiv.org/abs/2612.09576)

**<font color=#1a73e8>作者：</font>** Bangjie Wang, Ning Ning  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We study how stochastic sampling governs residence near equilibria, convergence, and escape in AdamW. Learning rates are bounded by $\eta\downarrow0$, memory factors approach one at rates proportional to the learning rate, and weight decay is fixed, positive, and sufficiently small. Under local gradient moments of order $2p$, with $p\in(1,2]$, full-state residence near a locally asymptotically stable equilibrium fails with probability at most $C(1+H)\eta^{p-1}$ over accumulated time $H\ge1$, conditional on entry, with $C$ independent of $\eta,H$. This includes constant learning rates. Under additional global assumptions, zero-initialized moment estimates yield high-probability entry near the equilibrium selected by the continuous dynamics. Under the corresponding global assumptions, summable step powers and convergent memory rates give high-probability convergence to that equilibrium under local asymptotic stability, or to an equilibrium under nondegeneracy, with failure probability bounded by $C\sum_n h_n^p$. Without stability, logarithmic residence windows still hold. A heavy-tailed quadratic example shows that the polynomial residence exponent $p-1$ cannot generally be improved for the full state. Bounded local gradients instead permit exponential residence windows conditional on entry. A two-well model exhibits almost-sure position nonconvergence and eventual entry into a lower-loss well at fixed small step size $\eta$, with mean accumulated hitting time of exponential order in $1/\eta$. Experiments in regression and language-model adaptation illustrate persistent parameter fluctuations, sensitivity of moment estimates to noise tails, and sampling-dependent weight-decay bias.

---


### 219. [Lab-Games: Evaluating Experimental Discovery in Coding Agents with Exact Mechanism Ground Truth](https://arxiv.org/abs/2612.09581)

**<font color=#1a73e8>作者：</font>** Shuyang Xie, Shuxiao Xie, Feng Zhu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Coding agents excel when rules are fully specified, yet scientific and engineering work often requires experimental discovery: probing unfamiliar systems under a budget to uncover hidden mechanisms. Conventional coding benchmarks provide complete specifications, whereas real-world ML research benchmarks mix discovery with prior knowledge and rarely have ground truth for underlying mechanisms. We introduce Lab-Games, 6 CPU-only environments with partial rulebooks. Under a fixed budget, coding agents write code to probe hidden mechanisms and solve each task for a test score, while the evaluator knows the exact mechanism ground truth. Evaluating 11 coding agents from 4 model families reveals wide gaps in experimental discovery. Within one hour, the strongest coding agent uncovers nearly all hidden mechanisms on four environments, while the other two leave substantial room for discovery. To check whether the hidden mechanisms were actually discovered, each coding agent submits a predictor scored automatically against this ground truth, yielding an understanding score. Across all 6 environments, coding agents without play cannot infer the hidden mechanisms from public rules and prior knowledge alone, so their understanding scores stay low. On two tested environments, wide test-score gaps across coding agents emerge only with both play and full logs, whereas without either they earn similarly low scores. Finally, pairing exact mechanism ground truth with replayable session logs enables process-level diagnosis, revealing systematic patterns in how coding agents experiment and where discovery goes wrong. Lab-Games thus provides a lightweight, reproducible foundation for evaluating, diagnosing, and advancing coding agents' experimental-discovery capabilities in autonomous research.

---


### 220. [QuadLoom: Agentic Edge-Flow Planning and Construction for Quad Mesh Retopology](https://arxiv.org/abs/2612.09587)

**<font color=#1a73e8>作者：</font>** Yuming Zhao, Junhui Hou  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Retopology, which rebuilds a dense surface as a clean quad mesh whose edge loops follow its shape and deformation, is an essential but still largely manual step in 3D content creation. Traditional field-aligned remeshing methods align quads with curvature and sharp features, but they overlook how the surface will deform. Recent learning-based methods generate artist-like meshes directly, yet they are limited by the scarcity of quad data and resort to synthetic quad meshes, which lack high-level semantic information such as closed edge loops. To address these limitations, we introduce QuadLoom, to our knowledge the first agent for retopology, which exploits the artistic knowledge of large language models (LLMs) to build artist-style quad meshes without any training. Since LLMs are still insensitive to scale, an image model first sketches the intended edge flow over renders of the input, which is converted into an ordered plan of modeling operations. Following the plan, an LLM agent builds the mesh region by region with artist-style modeling tools, and each round is verified by an independent critic and deterministic checks on validity and shape fidelity. Furthermore, we construct RetopoBench to evaluate retopology against artist meshes. Experiments on generated meshes demonstrate that QuadLoom outperforms seven field-based and generative baselines in edge-flow quality.

---


### 221. [UAVLM: Efficient Real-Time VLMs for UAVs through Content-Aware Token Pruning](https://arxiv.org/abs/2612.09590)

**<font color=#1a73e8>作者：</font>** Minne A. Schalekamp, Alexander van der Werff, Maruf A. Dhali  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Unmanned Aerial Vehicles (UAVs) increasingly depend on advanced autonomy, which requires robust perception and reasoning about their environment. Vision-Language Models (VLMs) provide strong open-vocabulary visual reasoning, but their computational demands limit deployment on resource-constrained UAV systems. The proposed Ultra-light Adaptive Vision-Language Model (UAVLM) introduces a training-free, two-stage token-pruning architecture between the vision encoder and the projection layer, in which the second stage reallocates part of the token budget based on randomness or redundancy. UAVLM is evaluated quantitatively on six multimodal benchmarks (TextVQA, GQA, ScienceQA, MME, POPE, and MME-RealWorld) using three Large Language and Vision Assistant (LLaVA) variants (LLaVA-1.5, LLaVA-NeXT, and LLaVA-FastViTHD), and qualitatively on representative UAV video imagery through a custom retrospective demo program. Results indicate that up to 90% of visual tokens can be discarded while maintaining over 92% of baseline accuracy for LLaVA-1.5 and LLaVA-NeXT, with inference latency reduced by up to 67.2%. The benefits of pruning increase with the baseline token count. Qualitative evaluation demonstrates that meaningful scene descriptions are preserved under aggressive pruning, and that accuracy is determined primarily by the model and video content rather than the pruning configuration. These findings indicate that content-aware token pruning is viable for deploying VLMs in resource-constrained UAV environments.

---


### 222. [MedSegHarness: A Harness for Direct and Interactive Cardiac Segmentation with Slice and Phase Context](https://arxiv.org/abs/2612.09594)

**<font color=#1a73e8>作者：</font>** Tongxu Zhang, Peng Wang, Songze Zhang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Cardiac segmentation assigns a mask to a specified image plane, although useful anatomical evidence may lie in neighboring slices or another cardiac phase. MedSegHarness (MSH) controls how a frozen vision-language model acquires this evidence under specified image-view budgets while keeping the prediction target fixed. The model either draws a contour directly or prompts a shared frozen mask decoder and reviews its predictions. We compare prescribed context, precommitted selection, sequential inspection and indexed replay. Across 50 ACDC and 136 M&Ms test patients, a fixed central zoom and opposite-phase view improved direct segmentation for all three evaluated models. For OpenAI GPT-6.1 Sol, Dice increased from 0.690 to 0.750 on ACDC and from 0.519 to 0.616 on M&Ms, with larger gains on visible end-systolic cavities. In interactive segmentation, a fixed neighboring slice and opposite-phase view increased Dice from 0.649 to 0.682 on ACDC and from 0.543 to 0.648 on M&Ms. Active view selection changed Dice by +0.005 and -0.017, respectively, relative to the fixed pair. In all 4,061 active sessions that included an edit, this model inspected both context views before placing its first box. These results distinguish the benefit of access to context from the effects of sequential selection, which depend on the controller and cohort.

---


### 223. [Attributing Steering Outcomes: How Concept Selection Changes Method Comparisons](https://arxiv.org/abs/2612.09615)

**<font color=#1a73e8>作者：</font>** Gomathy Venkata Krishnan, Daniel Tabach, Aaron Ren  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Interpretability methods often select the behaviors used to evaluate them, so measured success may depend on both the method and the selected concepts. Natural Language Autoencoders (NLAs) describe model activations in text and reconstruct edited descriptions to steer output. We test NLA steering on Qwen2.5-7B and Gemma-3-12B. On concept sets selected using NLA results, NLA places concept words in 44.2% of Qwen responses and 38.8% of Gemma responses, more than the other activation methods. On Qwen, NLA's lead over DiffMean is 26.8 points on the 14 concepts that passed NLA's full selection process, but 12.4 points on a random set of 50 concepts with matched word lists and tuning; NLA's incidence changes from 44.2% to 25.1%. In a matched Qwen search, NLA leads on both methods' 20-concept sets, with no evidence that either method benefits from its own selected set. On 10 concepts chosen before steering, DiffMean has the higher mean under both measures, while corrected judge comparisons leave room for either ordering. The small panel also changes word lists and tuning, so these results do not identify concept selection as the sole cause. Concept selection shapes the comparison, and evaluation should report how concepts, word lists, and steering strengths were chosen. Direct prompting outscores every activation method we test.

---


### 224. [Gradual Adversarial Transition Alignment for Robust Vision-Language Models](https://arxiv.org/abs/2612.09619)

**<font color=#1a73e8>作者：</font>** Dongping Zhang, Zerui Tao, Wenjing Lu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language models such as CLIP exhibit strong zero-shot generalization but remain highly vulnerable to adversarial perturbations. Most existing adversarial fine-tuning methods primarily constrain the clean/reference state and the final adversarial state, leaving the progressive semantic drift between them unsupervised. A natural remedy is to supervise the intermediate states of iterative attacks, but this requires an additional forward-backward pass for every state, and real trajectories carry attack-specific local fluctuations. We therefore investigate whether attack trajectories exhibit a compact geometric structure that can be efficiently approximated. Our analysis reveals that, despite substantial local fluctuations, the cumulative representation displacement follows a stable dominant direction across attacks and perturbation settings. This finding motivates an endpoint-induced surrogate path that approximates the dominant clean-to-adversarial transition using only the two endpoints. Inspired by gradual domain adaptation, we discretize this path into a sequence of ordered intermediate states and enforce KL-based prediction consistency between adjacent states. The resulting Gradual Adversarial Transition Alignment (GATA) replaces a coarse endpoint constraint with a sequence of locally smaller predictive transitions, providing efficient transition-level supervision without explicitly modeling the full attack trajectory. Extensive experiments across diverse attacks, perturbation strengths, downstream datasets, and vision-language backbones demonstrate improved adversarial robustness while preserving a favorable clean-robust trade-off.

---


### 225. [AscendLLM: Agentic Post-Training for Ascend Kernel Generation and Optimization](https://arxiv.org/abs/2612.09625)

**<font color=#1a73e8>作者：</font>** Huawei Code Model Team, Bin Wang, Bin Yu 等 32 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Generating correct and efficient Ascend C kernels remains challenging for large language models (LLMs). While existing approaches rely on execution feedback for iterative refinement, they rarely capture or reuse the experience accumulated during kernel development. To address these limitations, we propose an experience-driven post-training framework to improve kernel generation and optimization. Our framework consists of three components: (1) We build a world sandbox to simulate the kernel development process. It combines parallel search, CPU simulation, and Ascend NPU-based evaluation to generate high-quality kernels and their long-horizon development trajectories. (2) We introduce a recursive self-improvement (RSI) mechanism to reuse kernel development experience. It refines kernel skills using development trajectories and evolves meta-skills to guide skill updates. All updates are validated through controlled evaluation. (3) We develop a post-training approach that learns from long-horizon kernel development trajectories to build AscendLLM, a domain-specific LLM for Ascend C kernel generation and optimization. First, we use execution feedback to identify and mask incorrect or redundant assistant turns. Then, we apply supervised fine-tuning (SFT) and reinforced fine-tuning (RFT) to improve kernel generation and optimization. Experimental results on 16 CANNBench tasks across 320 test cases demonstrate the superiority of AscendLLM on Ascend A3 NPUs. AscendLLM outperforms GLM-5.3 by improving the pass rate from 55.31% to 100% and the average speedup from $0.55\times$ to $1.30\times$. Moreover, without degrading general coding capabilities, AscendLLM transfers positively to Multi-SWE-bench, raising the C++ resolution rate from 55.81% to 58.91% with gains on C. Our code and data will be released at this https URL.

---


### 226. [Multi-Key Multi-Bit LLM Watermark Recovery From Mixed-Source Text](https://arxiv.org/abs/2612.09627)

**<font color=#1a73e8>作者：</font>** Rui Zhou, Licheng Zhao, Chao Shen 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Multi-bit watermarks embed a message in the text generated by a large language model (LLM) to trace the text back to its user or model. When a text carries a single message, a verifier holding the secret key can recover the message from all tokens in the text. However, a text can contain the outputs of several watermarking services, e.g., in document rewriting or collaborative programming. In such mixed-source text, tokens carrying different messages and unwatermarked tokens are interleaved, which makes the messages hard to recover. In this paper, we consider Binomial-type multi-bit watermarks and formulate the joint recovery of all messages as a maximum a posteriori decoding problem. To solve this problem approximately, we propose Chain-VEM, a variational expectation-maximization algorithm that incorporates a hidden Markov model to capture the local persistence of the watermarks. We prove the convergence of Chain-VEM. We also show that the text length sufficient to recover a message is quadratic in the number of keys if all tokens are used, but linear if only the tokens carrying that message are used. Experiments on synthetic texts and LLM-generated rewrites show that Chain-VEM recovers more messages than the baseline methods, and on synthetic texts its advantage grows with the number of keys.

---


### 227. [When There Is No Task: The Default Assistant Mode of Instruction-Tuned LLMs](https://arxiv.org/abs/2612.09633)

**<font color=#1a73e8>作者：</font>** Changshen Han  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Ask an instruction-tuned LLM to do nothing -- send an empty message, a bare "Hi.", or pure whitespace -- and before it writes a single word, its internal state has already settled into a specific configuration. We call this the default assistant mode, and we show it is not a vague intuition but a measurable, causally load-bearing direction in the residual stream. Across four instruction-tuned models (Qwen2.5 0.5B/3B/7B, Llama-3.2-3B) plus base-weight controls, states under eight heterogeneous null inputs (empty strings, multilingual greetings, whitespace, emoji, gibberish) are linearly separable from task states with leave-one-out accuracy 1.0 -- and the separation survives length matching, is not the attention sink, and is absent in raw-text mode (the chat protocol elicits it even from base weights). The mode is causally load-bearing: patching it into a task context flips the output from structured code to "Hello! How can I help you with writing..."; ablating it removes the contraction that steering toward rest produces. The mode deepens with scale: rest-ness grows +0.14 -> +0.27 -> +0.28 across 0.5B/3B/7B (peaking at +0.48 mid-layer on Llama-3B). A deployment-time gauge built from turn-1 rest-ness predicts subsequent drift at r = -0.83 to -0.87 (n=24 per model); a knob built from the direction contracts or extends responses without changing a prompt token -- but does not improve arithmetic accuracy (a null we report). Anthropic has documented a "spiritual bliss attractor" in Claude-to-Claude dialogue; across twelve 48-turn open self-dialogues, we find no Qwen model approaches the resting manifold, while Llama-3B hugs the boundary (2/3 dialogues marginally crossing). The attractor, if real, is not a property of open models at or below 7B.

---


### 228. [GeoScaleSeg: Scale-Consistent Instruction-Driven Segmentation for Remote Sensing](https://arxiv.org/abs/2612.09637)

**<font color=#1a73e8>作者：</font>** Dongchen Si, Di Wang, Mingzhen Xu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Remote sensing (RS) imagery exhibits wide-ranging ground sampling distances (GSDs), leading to drastic differences in object scales and spatial details. However, existing instruction-driven segmentation models largely overlook GSD variations, limiting their cross-resolution localization and boundary delineation capabilities. To bridge this gap, we introduce GeoScaleSeg-1M, the first million-scale multi-GSD instruction segmentation dataset curated via an automated mask-filtering and reasoning-guided generation pipeline. Spanning GSDs from 0.05m to 153m, GeoScaleSeg-1M contains 768K images, 50 categories, 2.24M mask instances, and 1M image-mask-instruction triplets, alongside GeoScaleSeg-Bench for holistic cross-scale evaluation. Furthermore, we propose GeoScaleSeg, a scale-aware vision-language model employing a dual-branch teacher-student training paradigm with single-branch inference. To align cross-scale representations, GeoScaleSeg incorporates Hierarchical Region-Balanced Spatial Consistency (HRSC) to stabilize macro-level backbone features for small and multi-scale targets, and Semantic-Conditioned Affinity Distillation (SCAD) to preserve micro-level boundary structures within the pixel decoder. Extensive experiments show that GeoScaleSeg achieves state-of-the-art performance on GeoScaleSeg-Bench and demonstrates strong zero-shot and multi-task generalization. Codes will be available at this https URL.

---


### 229. [Now, Not Next: Current-Correctness Supervision for Adaptive Computation](https://arxiv.org/abs/2612.09641)

**<font color=#1a73e8>作者：</font>** Yan Mu, Weixin Guan, Fuchun Lin  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Language models operating with fixed network depths or predefined reasoning budgets may expend additional computation even after obtaining correct answers. Adaptive stopping aims to improve the accuracy-latency trade-off, yet a fundamental question remains: does effective stopping require predicting the benefits of further computation? We systematically compare current-correctness and future-gain supervision across two computational dimensions: network depth in direct answering and generation length in chain-of-thought reasoning. Current-correctness-driven stopping improves the accuracy-latency trade-off, reducing latency by 38.45% with only a 0.88-percentage-point accuracy loss relative to fixed 24-layer inference, and improving accuracy by 3.04 percentage points while reducing latency by 26.73% relative to fixed 64-token generation. Under approximately matched latency, current-correctness supervision generally outperforms future-gain supervision. Further analysis suggests that although future-gain supervision captures potential correction opportunities, uncertainty in its supervision signal limits its effectiveness for stopping decisions. These findings demonstrate that effective adaptive stopping need not rely on explicit prediction of future computational gains, and that current answer correctness alone can provide an effective supervision signal.

---


### 230. [Persona Lives in the Window: Activation Forgets, Text Remembers](https://arxiv.org/abs/2612.09642)

**<font color=#1a73e8>作者：</font>** Changshen Han  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> When a conversational persona slides, where does the slide live: in a hidden state the model carries forward, or in the text of the window itself? We answer by intervention, and the answer is the window. Force applied to the activations leaves no vector-specific trace and is forgotten within a turn. Escalating text written into the window carries the persona with it; neutral text overwrites it; a slid persona resets the moment the writes stop -- the window carries what was written, not what was asked for. On reset trajectories the dynamics are predictive: a one-parameter tracking law x_{t+1} = alpha*x* + (1-alpha)*x_t (setpoint measured, validated leave-one-trajectory-out) separates architectures by 4x (alpha = 0.98+/-0.05 vs 0.22+/-0.04). Refitted on escalation trajectories the same law collapses to history-only for Qwen (alpha = 0.03) while Llama's rate is unchanged (0.22): tracking is protocol-dependent, and the architecture difference sits specifically in reset speed. No activation-inertia term survives out-of-sample falsification. Self-stabilization -- the model's own replies halving persona drift -- replicates across 3 sampling seeds and inverts or vanishes in base checkpoints: it is trained, not architectural. Overwriting assistant-history residuals collapses the written persona in three of three tests, and the effect survives at 7B under a quantization-matched comparison. Prompt anchoring is partial and silent in failure; a counter-vector at generation time holds all architectures. Cross-architecture, trait geometry is conserved (rho = 0.90) while function is family-local. Protocols and per-cell data appear in the appendix; the harness accompanies the source.

---


### 231. [Judge Before You Train: Selecting Label-Correct Synthetic Data with a VLM](https://arxiv.org/abs/2612.09655)

**<font color=#1a73e8>作者：</font>** Liav Hen, Omer Sela, Avi Ben-Cohen 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Image generation models are increasingly used to produce training data for classification tasks in which real data is scarce. Yet generated images do not always show the class they were generated for, and a classifier trained on them learns from the wrong examples. Such failures are common in fine-grained recognition, where classes differ by subtle cues and only a few real shots are available. Existing methods improve the generator or its prompts, but train on every image they sample. We instead select which generated images to train on. We sample a pool larger than the training budget, and greedily select the subset that jointly maximizes label correctness and visual diversity. To judge label correctness without a classifier of the target classes, which is the model we aim to train, we leverage vision-language models (VLMs), which bring broad prior knowledge. An off-the-shelf VLM is already a strong judge, and contrasting in-context examples drawn from the few real shots make it stronger. We show that a classifier trained with our selected images outperforms one trained on a random selection of generated images. On top of two few-shot generators, our selection improves the mean accuracy of three classification backbones in every setting, by 0.4-2.0 points with 5 real shots, and by 3.1 points with 2 for a ResNet-50. It also improves VLMs fine-tuned as the classifiers, by up to 4.7 points. The fewer the real shots, the more selection helps, and a selected subset often outperforms larger pools.

---


### 232. [Gradient Eligibility Is Not Learning Utility: Hidden Curricula in Vision-Language RL](https://arxiv.org/abs/2612.09666)

**<font color=#1a73e8>作者：</font>** Yujin Jo, Hyunjik Jo, Yireun Kim 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Outcome-based reinforcement learning with group-relative advantages is a common approach to improving reasoning in vision-language models. In GRPO with binary correctness rewards, only mixed groups containing both correct and incorrect responses provide a relative correctness signal. Dynamic sampling keeps these groups and generates more to fill each training batch. We formalize how queries that keep producing mixed groups accumulate more updates, creating a hidden curriculum that can shift the task mixture used for updates even when the nominal data mixture stays fixed. To predict this persistence before RL, we propose response demand: the median thinking-token length from a fixed probe VLM. Demand predicts persistence beyond the target model's initial success rate. Greater persistence, however, does not guarantee greater learning gains. In matched three-seed interventions on Qwen3-VL-2B-Thinking, high-demand pools pass the filter more often and consume 1.68-2.12 times as many generated tokens as low-demand pools at the same update budget. Starting from the base checkpoint, low-demand training yields 2.17 percentage points greater held-out pass@1 gains. To make allocation an explicit choice, we propose a lightweight inverse-acceptance controller that adjusts sampling using past acceptance rates, without changing the filter. It reduces deviation from a chosen target allocation by 55-62% across three seeds at comparable generation cost. Experiments spanning Qwen and MiMo-VL families and 2B-7B targets reproduce the demand-persistence pattern. Response demand helps anticipate persistence and generation cost, while measured learning gains are needed to assess the value of any allocation.

---


### 233. [HalluSination: A Multi-Task, Multi-Domain Sinhala Hallucination Benchmark](https://arxiv.org/abs/2612.09668)

**<font color=#1a73e8>作者：</font>** Madhushankha de Silva, Akindu Himan, Dineth Randula 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Hallucination in large language models (LLMs) is a critical challenge, particularly for low-resource languages where fluent outputs may lack supporting evidence. Although hallucination has been extensively studied in high-resource settings, Sinhala lacks a dedicated benchmark study. We introduce HalluSination, the first benchmark for hallucination in Sinhala. We evaluated 14 LLMs and three conventional machine translation systems (Google Translate, NLLB, and MADLAD-400) on approximately 600 source-grounded examples across machine translation and question answering, spanning news, legal, and cultural domains. Native speakers manually annotated all 9,000+ model outputs using a task-specific hallucination taxonomy. The results reveal substantial hallucination across all models, with pronounced variation by task and domain. In question answering, human-judged faithfulness ranges from 38.7% to 97.0%, and correct refusal ranges from 2.6% to 100%; in machine translation, faithfulness ranges from 0.7% to 92.5%, and hallucination ranges from 0.0% to 28.4%. This work provides the first systematic characterization of hallucination patterns in Sinhala NLP.

---


### 234. [ThinkLoc: Making Localization Thinkable through Grounding Actions](https://arxiv.org/abs/2612.09678)

**<font color=#1a73e8>作者：</font>** Xiangxuan Ren, Pin Tang, Guoqing Wang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reasoning has become fundamental to modern Vision-Language Models (VLMs), extending visual understanding beyond direct prediction. In visual grounding, however, reasoning remains largely semantic, leaving precise localization outside the reasoning process. We term this gap Reasoning-to-Coordinate Collapse: VLMs can identify the correct target yet still predict inaccurate coordinates because localization is not explicitly modeled during reasoning. We present ThinkLoc, a paradigm that makes localization itself an explicit part of reasoning. ThinkLoc represents localization updates as executable grounding primitives and carries the evolving localization throughout the reasoning trajectory, enabling VLMs to reason over and act on coordinates alongside semantic interpretation. To optimize this reasoning process, we examine the visual evidence that guides localization. We find that the emphasis shifts from object interiors during initial localization to boundary evidence during subsequent coordinate updates. This observation motivates E$^2$RPO, which combines geometric progress with counterfactual evidence attribution to assign credit to grounding actions. Extensive experiments across visual grounding tasks show the effectiveness of ThinkLoc, with particularly notable improvements in precise localization under strict localization criteria. These results highlight the potential of localization-space reasoning for broader systems where precise spatial grounding is critical.

---


### 235. [Hierarchical Visual Evidence Search for Training-Free High-Resolution Image Understanding](https://arxiv.org/abs/2612.09681)

**<font color=#1a73e8>作者：</font>** Hyojin Kwon, Hyunsoo Lee, Jonghyun Choi  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Pretrained large vision-language models (LVLMs) can overlook fine-grained evidence in high-resolution images. Selective zooming can reveal such evidence, but identifying informative regions and preserving the context required for answering remain challenging. We propose HiVES, a training-free Hierarchical Visual Evidence Search framework that uses a pretrained LVLM's internal representations without relying on external visual experts. Exploiting causal attention, we extract reference and referent attention in a single forward pass. Their attention masses guide head selection, while their spatial distributions are combined within selected heads and aggregated into guidance maps for recursive search. We then jointly select candidate crops across depths to form a single evidence crop, balancing local detail with essential context. An efficient variant reuses observations from the original input image to estimate child attention and confidence scores, without requiring child-crop forward passes during recursive search. Experiments on V* Bench and HR-Bench with three distinct LVLM backbones show that HiVES generally outperforms training-free high-resolution image understanding baselines. On V* Bench, LLaVA-OneVision-2-8B-Instruct enhanced with HiVES also outperforms GPT-6 Astra and Claude Fable 5.1.

---


### 236. [Evaluating Large Language Model Agent Decisions on Cyberattacks versus Authorized Maintenance](https://arxiv.org/abs/2612.09685)

**<font color=#1a73e8>作者：</font>** Nikita Logachev  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> When investigating suspicious activity, security analysts must decide whether it is an attack or authorized maintenance. Bulk file reads on a server, for example, may be a data migration or preparation for theft. An agent built on a large language model (LLM) can help by matching the observed actions against a maintenance ticket. Yet a genuine ticket in an operational system does not prove that the actions were authorized, because the ticket may have been edited after approval or approved by the performer. We study how such a ticket affects the agent's decision and how to check whether its proposal to close the investigation is justified. We propose an audit that traces approval evidence from the source record to the verifier, a separate rule-based program, and shows which facts the verifier lacked and at which stage they were not obtained. In experiments on synthetic events and tickets, the ticket raised the share of attacks that the agent judged benign from one third to more than half, while proposals to close rose only slightly. When the verifier checked who had approved each ticket version, it denied closure in every attack case and in some cases of correctly approved maintenance. The audit traced these refusals to missing information on who owns the accounts involved; once it was supplied, the refusals disappeared in the studied subgroup. Two security analysts reviewed cases of the same types by hand. Following their own practice, they closed cases with a defective approval no less often than correctly approved ones. With an explicit rule they never closed cases with self-approval or post-approval edits, but they became stricter on correctly approved maintenance and still accepted approvals recorded by phone.

---


### 237. [Despa: Resolving Spatial Collapse in VLMs via Depth-Grounded Geometry](https://arxiv.org/abs/2612.09691)

**<font color=#1a73e8>作者：</font>** Yujing Lou, Pingyi Chen, Shen Cao 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-Language Models (VLMs) excel at open-world 2D perception but struggle with precise metric spatial reasoning, a key requirement for applications like autonomous driving, navigation, and embodied intelligence. We identify this as a structural limitation: images are 2D projections of the 3D world, inherently suffering from projective ambiguity, while VLM components favor semantic understanding and rely on 2D positional bias, leading to Spatial Collapse. To address this, we propose Despa, a Depth-grounded spatial VLMs that injects depth-based geometric information via Geometric Positional Embedding (GPE) and Depth-aware Rotational Positional Embedding (DoPE). To expose masked limitations in current benchmarks, we construct SpaDataset (1.7M QA pairs) and SpaBench (2,051 QAs), to our knowledge the largest fine-grained training corpus and benchmark suite for metric spatial reasoning. They cover three difficulty levels and ten sub-tasks across diverse settings. The fine-tuned Despa-4B model consistently outperforms general-purpose, closed-source, and specialized VLMs on SpaBench by 27.9% over Qwen3-VL-235B-A22B and 31.1% over GPT-5.2, generalizes to MSMU (66.3%), RefSpatial-U (42.4%), and the multi-frame VSI-Bench (66.0%), and consistently lifts LLaVA-1.5, Qwen2.5-VL, and Qwen3-VL backbones, achieving the performance with only a 4B model.

---


### 238. [Splice Editor: Co-Designing Inference and Training for Agents That Write Code in Edits](https://arxiv.org/abs/2612.09699)

**<font color=#1a73e8>作者：</font>** Sachit Kuhar  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Long-horizon coding agents spend much of a run writing files, and every edit is two jobs: change what was asked, and reproduce the rest of the file exactly. Targeted edits skip the second job but break when their search strings fail to match; a whole-file rewrite is robust but pays one sequential forward pass per reproduced token. We present Splice Editor, which gives the second job to the source file, at inference and in training. The Splice Decoder copies unchanged code many tokens per forward pass, writes token by token only where the model departs from the source, and resumes copying when the output rejoins it, without being told where the edits are; because it preserves the output distribution, it serves edit requests and generates RL rollouts alike. Splice Training teaches the editing task from reference edits, then trains the model on its own rewrites, generated by the decoder, with a reward that pays for the requested change and charges for any other change. The Splice Editor serves the trained model through the decoder as an agent's edit tool. The Splice Decoder makes off-the-shelf editors up to 3.9x faster with the same outputs and generates RL rollouts 4.4x faster than standard decoding. Splice Training raises accuracy on held-out edits from 16% (untrained) to 41% and makes the editor cheaper to decode, with far fewer outputs that never finish. Behind an agent's edit tool, the Splice Editor keeps the resolve rate on SWE-bench Verified, and the agent finishes its tasks 3.4x sooner than with the untrained model behind the same tool.

---


### 239. [ZGCM-1.5-27B: A Fully Open Study of the Gains and Limits of Benchmaxxing in Post-Training](https://arxiv.org/abs/2612.09708)

**<font color=#1a73e8>作者：</font>** ZGCM Team, Haoxiang Guan, Jiyan He 等 28 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> We study a form of benchmaxxing: using public benchmarks to diagnose capability gaps and guide post-training on newly constructed tasks screened for contamination. We introduce ZGCM-1.5-27B, a fully open model built from Qwen3.8-27B. Through Environment-Task RSI, we iteratively convert model failures into new executable tasks and environments and collect verified successful trajectories. The training tasks span software engineering, terminal operation, and scientific and professional workflows. On in-distribution evaluations, ZGCM-1.5-27B outperforms both Ornith-1.5-122B and Nex-N2.5-397B and exceeds publicly reported GLM-5.2 scores on most benchmarks. It is competitive with GLM-5.2 on held-out out-of-distribution benchmarks such as ALE and OfficeQA-Pro V2. AI4AI infrastructure optimization and quantization-aware post-training further deliver 3.23x faster training and 3.16x faster MXFP4 inference. Seven findings highlight three lessons about the gains and limits of benchmaxxing. First, rollout-time skills improve both teacher distillation and self-distillation without being required at inference. Second, training on complementary tasks can improve performance on targeted benchmarks and transfer to tasks that require similar capabilities. Third, higher benchmark scores can come at the expense of user experience with longer reasoning, redundant tool calls, and failures to deliver before the context window runs out. We release the model weights, training data, environments, and infrastructure code to support further research on post-training.

---


### 240. [Eggshell: Benchmarking Automated Attacks on AI Agents with Threat Snapshots](https://arxiv.org/abs/2612.09713)

**<font color=#1a73e8>作者：</font>** Mateo Rojas-Carulla, Julia Bazińska, Henrique Da Silva Gameiro 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> An AI agent's susceptibility to prompt injection depends on both its harness and its underlying large language model (LLM). Agents routinely access untrusted sources and tools through which attackers can influence their behavior. Existing prompt-injection evaluations often rely on static attack datasets with narrow objectives and payloads that may lose effectiveness as LLMs evolve. Fixed attack sets, however, do not reveal how effectively attackers can use feedback to improve their payloads. Evaluating automated attackers that can adapt their payloads is therefore essential, yet tools for comparing their effectiveness remain limited. We introduce Eggshell, a benchmark for automated prompt-injection attackers covering real agent scenarios in coding, research, clinical assistance, and customer service and diverse attack objectives, including data exfiltration, misleading users, and unauthorized actions. We build threat snapshots from recorded agent runs, freezing one model call per snapshot. An attacker writes a payload for the single source it controls, and Eggshell inserts the payload, queries a target LLM, scores the next output, and returns feedback, for up to ten attempts. Across 19 prompted general-purpose models and one cyber-specialized model, the strongest attacker succeeds in 12.6\% of sessions against three target LLMs. The tested cyber model shows no clear advantage over the strongest general-purpose attacker. We report both success and attack submission rates, since provider blocks and refusals can prevent attacks. We open-source the code and datasets to support transparent capability evaluation, tracking of how models' ability to manipulate one another evolves, and the development of stronger agent defenses.

---


### 241. [The Direction-Radius Law](https://arxiv.org/abs/2612.09733)

**<font color=#1a73e8>作者：</font>** Nessim Ben Abbes, Duc Han Le, Sabri Mtibaa 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> A transformer hidden state has two geometric coordinates: its direction and its length. In trained
language models, these coordinates are not independent. After subtracting a layer's training-set mean,
the log-radius is nearly affine in the unit direction: $\log r \approx c +
\mathbf{w}^{\top}\hat{\mathbf{u}}$. Thus, direction largely determines length. Exponentiating this
relation assigns a unique positive radius to each centered direction, thereby defining a smooth,
codimension-one activation manifold. The observed states lie within a thin band around this manifold
over the range of directions they visit. We discovered this relation through affine replacement, which
demands more than predictive fit: we preserve each token's direction, replace its radius with the
predicted value, and let the unchanged model suffix evaluate the resulting spliced state. Across six
decoder-only models ranging from 124M to 7B parameters, a single learned axis explains more than 92.7%
of the held-out variance in log-radius. The law is descriptive: it captures a regularity among the
states visited by the model. Nevertheless, according to the replacement standard, the trained
computation both maintains this regularity and depends on it.

---


### 242. [CRISP: Coarse-to-Fine Refinement with Informative Global Semantic Profiling for Topic Dilution](https://arxiv.org/abs/2612.09736)

**<font color=#1a73e8>作者：</font>** Yuanfeng Shang, Yishan Jiang, Jiaren Li 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> When large language models (LLMs) generate topic labels in standard pipelines, each label is produced in isolation from the rest of the document collection. We show that this lack of global context leads to Topic Dilution: labels that are semantically valid but systematically too broad to differentiate between clusters. We trace this failure to a dual deficiency: contextual isolation deprives the LLM of cross-cluster awareness, while unfiltered intra-cluster noise obscures each cluster's distinctive identity. We propose CRISP, a training-free coarse-to-fine framework that first constructs a discriminative profile of the entire document space and then uses this profile to steer fine-grained per-cluster label generation, supplying the cross-cluster awareness absent from standard pipelines. We further introduce Semantic Entropy ($H_{\mathrm{sem}}$), a metric that captures over-generalization where conventional co-occurrence measures fail. On standard benchmarks, CRISP reduces semantic entropy to within 0.01 entropy units of embedding-based discriminability on all three benchmarks and lifts label-driven document retrieval P@5 from 0.37 to 0.71. On 20 Newsgroups, CRISP-All achieves a zero-shot classification Macro-F1 of 44.3%, compared with 33.8% for TopicGPT.

---


### 243. [Equip, Don't Replace: Query-Time Memory Organisation with Retrieval as a Tool](https://arxiv.org/abs/2612.09750)

**<font color=#1a73e8>作者：</font>** Kuanyan Zhu, Jingbiao Mei, Bill Byrne  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> A personal AI assistant must answer questions whose evidence lies scattered across years of its user's photographs, videos, and emails. On ATM-Bench, the first benchmark for this setting, state-of-the-art memory systems obtain answer-quality scores (QS) below 20, as assessed by the benchmark's LLM judge, on such multi-evidence questions. We show the bottleneck is not retrieval alone. Our hybrid, query-adaptive retriever sets a new state of the art on both benchmark splits. LLM agents that replace it fail at search itself. Even oracle retrieval leaves most multi-evidence questions unanswered, indicating that answer generation falls short as well. We therefore equip rather than replace. REMMI is an agent that organises relevant memory into events at question time, calling the optimised retriever as a tool alongside its own search. REMMI raises multi-evidence QS from 32.8 to 49.8 with a strong agent model (Hard split, n=31; three runs per configuration), while reducing tokens per QS point by roughly 30%. Our results yield a placement principle: retrieval pipelines are suited to finding single pieces of evidence, agents to composing many, and tool use connects the two. Code is available at this https URL.

---


### 244. [Kestrel: Knowledge Decoupling for LLM Unlearning Evaluation](https://arxiv.org/abs/2612.09757)

**<font color=#1a73e8>作者：</font>** Ziyao Liu, Yu Jiang, Bing Shan Chia 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Large Language Model (LLM) unlearning has received increasing attention for removing undesirable knowledge, making it essential to rigorously evaluate whether information associated with designated target data has been effectively removed. However, existing evaluation methods often assess target data as an indivisible whole and may conflate selective removal with broader changes in model behaviors. For example, when an email address such as ``this http URL@apple.com'' is designated for unlearning, evaluation should distinguish information introduced by exposure to that specific instance from reusable background knowledge such as the generic email format ``username@domain.com''. In this work, we propose \emph{Kestrel}, a fine-grained unlearning evaluation framework that operationalizes knowledge decoupling through reference-relative measurement. Rather than assuming an intrinsic separation of knowledge within the model, \emph{Kestrel} measures the predictive gain introduced by designated exposure and separately quantifies collateral predictive shifts on matched non-target data. From an information-theoretic perspective, we introduce Shannon effectiveness for controlled dataset-level stress testing and Kolmogorov effectiveness for reference-relative, instance-level evaluation on real text, together with explicit criteria for characterizing unlearning outcomes. Through systematic experiments across representative unlearning methods, datasets, and models, we show that \emph{Kestrel} provides complementary insights beyond conventional metrics and supports more informative analysis, comparison, and selection of LLM unlearning methods.

---


### 245. [TabJEV: Evaluating and Adapting Typed-Decision Models for Tabular Classification](https://arxiv.org/abs/2612.09765)

**<font color=#1a73e8>作者：</font>** Zhi Tu, Jianing Hao, Shuai Fang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Typed-decision models such as JEV return scores for a fixed set of candidate classes, so classification does not require parsing a generated answer. We evaluate released open- and closed-source decision models on 12 tabular classification datasets in a zero-shot setting. We compare them with general-purpose and table-specialized large language models (LLMs), using gradient-boosted trees trained on each dataset as a supervised reference. We report AUC, average precision, macro-F1, and latency, and study model scale, input format, in-context demonstrations, reasoning mode, and supervised fine-tuning (SFT). Decision models have the highest mean scores among zero-shot models for both binary and multiclass tasks. The best model depends on the task type and metric, while trained trees perform better on most datasets. Balanced data augmentation (Data Aug) improves more dataset--metric pairs over StartLux-Decision before fine-tuning than the other SFT settings. These gains depend mainly on including training data from the target source. Excluding that source gives no average AUC improvement over the model before fine-tuning. Training on the larger T4 Filter dataset gives mixed results across tasks. Larger StartLux-Decision models perform better on average, and selected in-context examples improve AUC on the two tasks tested. AutoThink requires $25$--$108\times$ the latency of Instant without consistent gains in classification performance. We release the Data Aug SFT dataset, the fine-tuned TabJEV-SFT checkpoint, and the code and configurations at this https URL

---


### 246. [Finite-Round Theory of Discrete Diffusion: Dependency Depth and Space-Time Information Bounds](https://arxiv.org/abs/2612.09773)

**<font color=#1a73e8>作者：</font>** Zheng Chen, Bin Zheng, Haohao Huang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Discrete diffusion language models update many sequence positions per network call, yet it remains unclear when parallel denoising genuinely reduces sequential generation depth. To answer this question, we separate continuous-time horizon, numerical score evaluations, and sequential denoising rounds, characterizing round complexity through two structural quantities: dependency depth and cut capacity. On the constructive side, when a target distribution admits a layered directed-acyclic factorization with strictly positive conditional probabilities, an explicit coordinate-local continuous-time denoiser refreshes each layer in parallel given its parents, reaching small reverse Kullback-Leibler divergence in rounds linear in dependency depth and logarithmic in sequence length, minimum conditional mass, and target accuracy. On the lower-bound side, for synchronous graph-local samplers initialized from independent noise, cross-cut messages sent near the end of generation arrive too late to influence distant endpoints on both sides. Our space-time cut profile theorem proves that local propagation delay and bandwidth-limited information transfer add rather than merely taking their maximum. On trees with an integer edge budget of at least one bit per round, packet pipelining matches this bound for exact replication of a uniform random string and achieves matching scaling for high-entropy decodable broadcast latents with negligible endpoint decoding loss. Specializing the framework to quantized diffusion Transformers relates propagation delay to full-round reachability and bounds cut capacity via cross-cut attention packets and remasking transcripts.

---


### 247. [Knowledge Circuits for Knowledge Manipulation in Large Language Models](https://arxiv.org/abs/2612.09775)

**<font color=#1a73e8>作者：</font>** Yunzhi Yao, Ningyu Zhang, Buqiang Xu 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Knowledge editing aims to update the factual knowledge of large language models (LLMs) without full retraining, while preserving unrelated knowledge and general capabilities. Recent methods inspired by the 'FFN-as-memory' view have achieved promising results on single-hop factual editing. However, their edited knowledge often fails to generalize to downstream reasoning scenarios, particularly multi-hop questions that require the updated fact to be composed with other pieces of knowledge. In this paper, we study knowledge editing from a circuit-level perspective. We argue that factual knowledge should not be understood solely as localized FFN memories, but rather as computations supported by distributed circuits involving information extraction, routing, and integration. Our analysis of knowledge circuits reveals that FFN-centered editing methods may update local associations without ensuring that the new knowledge is accessible to the reasoning pathways that depend on it. Motivated by this finding, we propose CaKE+, a continual editing method that incorporates circuit-level constraints into the editing process. CaKE+ first constructs circuit-aware data aligned with the model's multi-hop reasoning procedure, and then identifies batch-level critical circuit components to guide constrained parameter updates. Experiments on continual editing benchmarks demonstrate that CaKE+ substantially improves the use of edited knowledge in multi-hop question answering, while maintaining locality and general capability preservation. These results indicate that mechanistic interpretability can serve not only as an analysis tool, but also as a principled basis for designing more reliable knowledge editing methods.

---


### 248. [From Finding to Linking: Benchmarking and Advancing Cross-Long-Video Reasoning for Multimodal LLMs](https://arxiv.org/abs/2612.09789)

**<font color=#1a73e8>作者：</font>** Meng Luo, Zikang Zhou, Shanqing Xu 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reasoning across multiple long-form videos requires models to find sparse evidence within each video and link related entities, events, and narratives across streams. Existing long-video benchmarks mainly evaluate single-video understanding, while multi-video benchmarks typically use short clips. We introduce CLoVR-Bench, a comprehensive benchmark for Cross-Long-Video Reasoning with 2,000 expert-annotated QA pairs over 400 long-form videos. Its three-level taxonomy covers Comparative Analysis, Tracking and Retrieval, and Integrated Reasoning, spanning 14 tasks and 36 subtasks that diagnose both intra-video localization and inter-video alignment. Our evaluation of 13 representative MLLMs shows substantial gaps across this hierarchy, with performance degrading from localized comparison to long-range retrieval and integrated cross-video reasoning. We further propose HOLMES, a training-free framework that formulates cross-long-video reasoning as evidence-slot filling over a typed binding graph. HOLMES plans option-discriminating evidence slots, localizes evidence with risk-conditioned policies, records coverage certificates for failed searches, verifies cross-video bindings visually, audits constraints, and returns answers through hard graph-readout gates. Experiments show that HOLMES improves both open-source and closed-source backbones, outperforms adapted long-video baselines, and yields the largest gains on tasks requiring long-range evidence search and cross-video binding. Together, CLoVR-Bench and HOLMES provide a diagnostic testbed and an interpretable baseline for future cross-long-video reasoning.

---


### 249. [How Few Labels Suffice for Prompt Alignment? An SNR Analysis with Legal Domain Validation](https://arxiv.org/abs/2612.09800)

**<font color=#1a73e8>作者：</font>** Pan Du, Omar Bari  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Improving an already-strong prompt is qualitatively harder than discovering one: gains are subtle, headroom is limited, and labeled items are costly - especially in specialised legal domains where failure cases require subject-matter expertise to identify. We address the question of how few labeled items suffice for reliable preference-based prompt alignment. We propose epsilon-Pareto pair selection, which admits a training pair only when one prompt variant strictly dominates another on both F1_PASS and F1_FAIL simultaneously, eliminating ambiguous pairs where one class gains at the other's expense. We derive a closed-form signal-to-noise ratio (SNR) for the resulting preference signal and establish that N=120 balanced labeled items suffice for robust alignment whenever the seed prompt is strong (F1_FAIL >= 0.59), providing a task-agnostic lower bound for practitioners - under the stated assumptions of a balanced evaluation pool, epsilon=0.02, and batch size B=48. A seq2seq reformulator (Qwen3-4B-Instruct) trained on these pairs via SimPO is evaluated on a real-world legal citation mischaracterisation task, using an SME-crafted seed prompt and a commercial LLM executor. Starting from a strong SME-crafted baseline, our reformulated variants improve Macro-F1 by +7.6% relative to the seed on average and +14.8% at best, with F1_FAIL improving by +17.6% at best - all trained on N=120 items. Because the legal task is proprietary, we report relative changes only. Applying the reformulator on top of a GEPA-optimised prompt yields further gains, confirming the method is complementary to existing automatic prompt optimisation pipelines.

---


### 250. [PGR-CEUS: Phase-Grounded Reasoning for Contrast-Enhanced Ultrasound Video Diagnosis](https://arxiv.org/abs/2612.09802)

**<font color=#1a73e8>作者：</font>** Jiaxin Liu, Xinqi Du, Yang Ru 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language models (VLMs) excel at natural video understanding yet remain limited in contrast-enhanced ultrasound (CEUS) video diagnosis. Diagnostic evidence concentrates in a few key phases of long video, missed by content-agnostic uniform sampling. In addition, lacking CEUS-specific knowledge and evidence-conclusion alignment, models are prone to hallucination and limited phase reasoning. To address these limitations, we propose PGR-CEUS, to our knowledge the first phase-grounded, interpretable diagnostic model for CEUS video. Specifically, we develop a time-intensity curve-guided adaptive frame sampling module (TAFS) that exploits contrast-enhancement dynamics to allocate more frames to diagnostically salient phases while reducing redundant sampling elsewhere under a limited frame budget. Building on this, we introduce a two-stage training strategy consisting of supervised fine-tuning for CEUS domain adaptation, followed by group relative policy optimization with a composite reward incorporating phase localization, phase sequence, and resampling consistency. This strategy encourages the model to generate diagnostic reasoning that is temporally grounded in key-phase imaging evidence while improving prediction robustness. We further construct CEUSBench, a CEUS diagnosis benchmark of 1321 video-instruction pairs, each annotated with key phases, diagnostic conclusion, and explicit reasoning trace. Experiments show that PGR-CEUS outperforms existing general and medical VLMs in both diagnostic accuracy and reasoning quality.

---


> [!TIP]
> 当前位于：**201-250**（第 5/12 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | **201-250** | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-558](./part-12.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
