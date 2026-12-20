# 🧠 大模型相关研究 | 2026年12月21日

> 本类共 **280** 篇论文：已确认 **254** 篇，待复核 **26** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**1-50**（第 1/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：**1-50** | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-280](./part-06.md)

---

### 1. [Understudy: Training-Free IP Protection for Text-to-Image Generation by Reference-Based Early Audit and Escalating Repair](https://arxiv.org/abs/2612.27258)

**<font color=#1a73e8>作者：</font>** Akio Hayakawa, Masato Ishii, Takashi Shibuya 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We propose Understudy, a training-free method that prevents text-to-image models from generating a protected IP, such as a copyrighted character, while preserving the rest of the user's request and IP-unrelated outputs. We identify saturated prompts, which produce the IP for nearly every seed, whether they name it (named) or only describe its attributes (attribute-based). On these prompts, steering the generation away from the IP is not enough to avoid it, and a protection must provide an alternative condition that specifies what should appear in place of the IP. Prompt rewriting and anchor-based concept erasure provide such a condition, but rewriting often leaves the IP on attribute-based prompts, and erasure can degrade IP-unrelated outputs. Understudy instead modifies each prompt only as much as needed to avoid the IP. It audits each candidate image at an early generation step against a few reference images of the IP. It regenerates only the rejected candidates, first with a rewritten prompt and then with image anchors that specify an alternative appearance. Experiments with FLUX.1-dev show that Understudy achieves IP detection rates 2.5 to 5.5 times lower than the best baseline on saturated prompts, while preserving most of the request and IP-unrelated outputs. It also protects characters that no LLM or VLM can name, on which every baseline leaves the IP far more often. Code and demo are available at: this https URL

---


### 2. [A probability-anchored method for second-stage adjudication of suspected duplicate reports in pharmacovigilance: algorithm development and validation](https://arxiv.org/abs/2612.27260)

**<font color=#1a73e8>作者：</font>** G. Niklas Norén, José Antonio Maza Larrea, Jim W. Barrett  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Background: Duplicate adverse event reports may distort statistical analyses and impede human review in pharmacovigilance. Computational requirements limit assessment depth in duplicate screening, so false positives and missed duplicates remain. Objective: To evaluate whether probability-anchored, context-sensitive adjudication improves precision after duplicate screening and assess its effects on recall. Methods: vigiTwin uses structured report data, contextual database frequencies and optional large language model extraction of demographic and source-context information. Subsequent classification is deterministic, assessing first non-independence, then same-case identity. In VigiBase, the WHO global database of adverse event reports, precision was assessed using 50 human-labelled pairs flagged by vigiMatch, and recall in three held-out duplicate reference sets: FDA Gold (n=29), FDA Silver (n=84) and MHRA (n=100). Structured Case-Level Examination assessed method behaviour and reference-label uncertainty. Results: Adjudication increased observed precision from 78% (39/50; 95% CI 65-87%) to 90% (36/40; 77-96%), excluding 7 of 11 nominal false positives while retaining 36 of 39 nominal true positives. Six of seven nominal errors had possibly incorrect reference labels and one was genuinely ambiguous. No reviewed correct classifications in this set had apparent reference-label issues. End-to-end recall was unchanged for FDA Gold (52%) and FDA Silver (39%), and fell from 47% to 45% for MHRA. Applied to all reference pairs, vigiTwin recognised 69%, 70% and 74% of duplicates, respectively. Of 17 sampled vigiTwin false negatives, 10 were genuinely ambiguous in VigiBase and four possibly incorrectly labelled. Conclusions: Second-stage adjudication improved precision while retaining 92% of nominal true positives. Combining vigiTwin with more sensitive screening may improve end-to-end recall.

---


### 3. [CWAGraph: Retrieving What Was Never Explicitly Identified in Graph-Based RAG](https://arxiv.org/abs/2612.27273)

**<font color=#1a73e8>作者：</font>** Zhitao Yin, Ruiheng Zhu, Ganlin Xu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Unlike chunk-based Retrieval-Augmented Generation (RAG) methods which retrieve information only from text passages, graph-based RAG methods improve their performance through entity-relation graphs. However, existing graph-based RAG methods typically represent graph facts under the Open World Assumption (OWA), where an absent edge (relation) means unknown rather than false. This principle is problematic for many closed corpora including technical manuals and regulations, where rules are generally stated through scope-bounded statements (such as all X, except Y or only Y) named as local completeness statements(LCSs) in this paper. LCS apply rules to every unmentioned in-scope entity which cannot be explicitly and completely represented by the OWA graph. To address this problem, we propose CWAGraph, which is a graph-based RAG framework augmented with a Closed World Assumption (CWA) layer representing local scope and boundaries for LCSs. The CWA layer identifies which entities are governed by each statement and makes the corresponding closed-world evidence retrievable from those entities, thus enhancing the performance of question answering (QA) involving LCS (called as LCS resolution in this paper). To better evaluate RAG systems' performance on LCS resolution, we further introduce a new QA benchmark SetQA consisting of 493 QA instances involving LCSs across two source domains and three difficulty levels. Our experiments on SetQA reveal that CWAGraph consistently outperforms chunk-based and graph-based RAG baselines.

---


### 4. [Reliable Activation Steering under Sampling](https://arxiv.org/abs/2612.27282)

**<font color=#1a73e8>作者：</font>** Kristiyan Sakalyan, Niklas Herbster, Tommaso Tosato 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Activation steering offers a lightweight way to control the behavior of a language model without modifying its weights. Despite the probabilistic nature of language models, prior work typically derives steering interventions from static data and evaluates them on a single response per prompt. Such evaluations can conceal tail risks, as even rare failures can affect many users at deployment scale. In this work, we evaluate six steering methods and find that they are unreliable under repeated sampling, and that increasing steering strength degrades free-form answer quality without eliminating these failures. To address this, we use reinforcement learning on sampled responses to jointly optimize a steering direction and a small MLP that adjusts steering strength at each token, while preserving model behavior on benign inputs. Compared with the most reliable prior methods, our method increases the probability that eight independently sampled responses to the same prompt all succeed from 30.1% to 85.6% for refusal removal and from 64.8% to 81.0% for honesty on MASK. Our findings highlight the importance of evaluating steering under repeated sampling to uncover tail risks and learning interventions from the distributions of responses they induce to improve reliability.

---


### 5. [PromptMorph: LLM-Driven Workflow for Text-to-3D Parametric Modeling in Architecture](https://arxiv.org/abs/2612.27304)

**<font color=#1a73e8>作者：</font>** Stella Salta, Miltiadis Katsaros  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> This paper introduces PromptMorph, an exploratory workflow designed to automate the generation of 3D parametric models in architecture using Large Language Models (LLMs) like chat-GPT, Python and Grasshopper. It bridges natural language and image inputs with computational design, enabling architects and designers to create editable parametric models via Python, without requiring extensive coding expertise. Central to this approach is a novel image-based prompt engineering method, specifically developed for design disciplines, which translates conceptual and visual information into Python-generated parametric geometries. As an exploratory, design-based methodology, this research serves as a proof of concept, demonstrating that LLMs can effectively translate text or image prompts into 3D parametric models. The workflow investigates the feasibility of integrating these tools, addressing challenges such as debugging and iterative refinement to ensure outputs align with complex design intent while remaining adaptable and editable. However, it also highlights the need for unified integration within design platforms and further advancement in methodologies to streamline and enhance its application. The framework demonstrates significant potential to enhance iterative design processes by producing accurate and adaptable geometries, reducing manual scripting effort and enabling faster exploration of design alternatives. It supports precise modeling outputs, valuable for later design phases, establishing a foundation for advancing LLM-assisted computational design.

---


### 6. [MinervaE: Training an Open-Source Multilingual MoE with Two Pivot Languages](https://arxiv.org/abs/2612.27322)

**<font color=#1a73e8>作者：</font>** Luca Moroni, Raffaele Pisano, Bruno Francesco Nocera 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large Language Models (LLMs) are increasingly capable, yet the data and training processes underlying their capabilities often remain opaque. While recent open-source efforts improve reproducibility, they remain largely English-centric, limiting the study of training strategies that treat multiple languages as equally central. To address this, we introduce MinervaE, an open-source multilingual Mixture-of-Experts (MoE) language model with 20B total parameters, of which 3B are active per token. MinervaE is pretrained on approximately 8.3T tokens spanning 24 European languages, with English and Italian serving as pivot languages. We release the training data, intermediate checkpoints, and comprehensive documentation. MinervaE features a bi-pivot tokenizer optimized for Italian morphology and tokenization efficiency, and a three-stage pretraining strategy that progressively improves data quality. The model achieves strong general performance and leading results on Italian linguistic and cultural benchmarks. MinervaE offers an open, reproducible case study of large-scale multilingual training with dual pivot languages.

---


### 7. [Concept Erasure Is a Finite-Sample Problem: The In-Sample Illusion, and Sparse Autoencoders as a Label-Efficient Prior](https://arxiv.org/abs/2612.27328)

**<font color=#1a73e8>作者：</font>** Arsalan Kaleem  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Concept erasure is judged by leakage: how accurately a fresh probe recovers the erased attribute. We show that how this number is computed decides what it says. Fitting the eraser on the pool that the leakage probe is trained and tested on gives leakage below chance (0.37 to 0.40 for LEACE and mean-difference projection on Pythia-70M and Qwen2.5-0.5B). Fitted on separate data, linear erasure becomes a sample-size curve: leakage after LEACE falls from 0.94 at 50 examples to 0.63 at 1508 on Bias in Bios, and a plug-in formula from pool statistics predicts the curve without training a probe. The debiasing benefit arrives earlier than erasure: accuracy on balanced out-of-distribution data plateaus by about 1000 examples while leakage is still 0.66 to 0.71. Sparse autoencoder trimming, applied per token, does not improve with more labels and beats linear erasure only below 100 to 250 examples. Used as a prior instead, the dictionary cuts the labels erasure needs: projecting out the span of decoder atoms ranked with 50 labels matches LEACE fitted on about 740 on Pythia, holds at equal cost to the retained task, and adding LEACE on top beats LEACE alone at every sample size. On Bias in Bios an unlabelled ranking gets most of the way, because gender is salient in the dictionary. Linear guardedness can coexist with near-perfect nonlinear recovery: on the synthetic corpus an MLP probe reads the attribute at 0.97 after LEACE. Code and results: this https URL.

---


### 8. [SAEarth: Interpreting Earth Embeddings with Sparse Representations and LLM Agents](https://arxiv.org/abs/2612.27330)

**<font color=#1a73e8>作者：</font>** Wenrui Xu, Gabriel Agostini, Joshua Blumenstock 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Earth embeddings encode rich geospatial information, but their dimensions are not interpretable, hampering downstream applications. Here, we translate Earth embeddings into interpretable, sparse representations by (1) training a sparse autoencoder on the embeddings and (2) developing an agentic approach to describe each sparse dimension from satellite imagery (e.g., fields crossed by "dark, winding hedgerows"). We show, on two widely used Earth embeddings (AlphaEarth and TESSERA), that our sparse representations are both interpretable and information-preserving: our natural-language descriptions accurately describe the sparse dimensions, and the representations largely preserve the information in the original embeddings with only slight decreases in downstream performance. Both steps of our pipeline improve on natural alternatives: sparse representations are more interpretable than the original embeddings or dense representations, and our agentic approach produces more accurate descriptions than alternative approaches. Finally, our sparse representations yield interpretable insights in real-world applications, including wealth prediction and conflict monitoring. We release our representations, interpretations and code at this https URL, with an interactive concept explorer at this https URL.

---


### 9. [Model Compression and Inference Acceleration for Large Language Models: A Survey](https://arxiv.org/abs/2612.27335)

**<font color=#1a73e8>作者：</font>** Weizhong Huang, Yuexiao Ma, Xiawu Zheng 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> As large language models (LLMs) scale, multimodal contexts and reasoning chains grow longer. Shared weights dominate static costs, while sequential decoding and growing key-value (KV) caches drive per-request costs. To lower these costs, model compression reduces weight storage or computation offline, while inference acceleration cuts computation and memory traffic at runtime. Most surveys treat the two paradigms separately. Even those covering both offer limited guidance on three questions. When should practitioners choose model compression or inference acceleration? How can they preserve key capabilities? How can they combine methods to improve end-to-end efficiency? To answer these questions, we survey both paradigms from a unified deployment perspective. First, we develop a request-level latency and memory framework linking serving systems to nine method families: quantization, pruning, distillation, low-rank decomposition, efficient architectures, prompt and visual-token compression, KV-cache optimization, speculative decoding, and adaptive computation. Drawing on text and multimodal benchmarks, we show how architecture, batch size, context length, and modality shift bottlenecks and affect end-to-end gains. Second, we explain why stable averages can mask sharp declines in multi-step reasoning, long-range recall, and visual perception. We review safeguards including sensitive-unit protection, nonuniform budget allocation at six levels, error repair, exact verification, and fine-grained testing. Third, we synthesize reported results and mechanism-based assessments in an interaction matrix showing when combinations may amplify speedups, restore accuracy, yield diminishing returns, compound errors, or cause system conflicts. Finally, we derive a four-step deployment workflow for five serving scenarios and outline four open research directions.

---


### 10. [Experience Is Not Evidence: Toward Evidence-Governed Memory for Clinical Diagnostic Agents](https://arxiv.org/abs/2612.27408)

**<font color=#1a73e8>作者：</font>** Zijian Xu, Hongyu Chen, Tahmid Hussain 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Self-evolving LLM-based medical agents promise to improve as patient encounters accumulate. Memory is central to this process, allowing lessons from completed encounters to persist beyond the cases that produced them. Yet experience is not evidence, and a case-derived lesson does not earn authority to guide subsequent patients merely because it can be stored or retrieved. We therefore propose EviMem (Empirically Informed Experience Memory), a framework for moving self-evolving clinical diagnostic agents toward evidence-governed memory by separating case-level experience formation from cross-patient reuse qualification. After completing each diagnosis, the agent reflects on the patient's clinical trajectory and organizes the resulting case-derived experience into candidate memories. Each candidate is evaluated by comparing diagnostic outcomes with and without the memory across patient-disjoint eligible cases. Candidates with sufficient empirical support enter the Active memory bank. At inference, only applicable Active memories may guide diagnostic inquiry, while the final diagnosis remains grounded in current-patient observations. On MedDialogRubrics, EviMem achieves a diagnostic Accuracy of 61.87%, outperforming Raw Experience by 5.80 percentage points. In an independent accumulation analysis, Accuracy increases from 52.3% with 250 Source cases to 57.2% with 1,000 Source cases, indicating an overall improvement as qualified experience accumulates. These findings support cross-patient outcome qualification as a practical step toward evidence-governed experience reuse.

---


### 11. [Leveraging Similar Patient Context from Longitudinal EHRs to Enhance LLM Clinical Prediction](https://arxiv.org/abs/2612.27409)

**<font color=#1a73e8>作者：</font>** Zijian Xu, Hongyu Chen, Qi Xu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) can analyze textualized longitudinal electronic health records (EHRs), but their predictions are sensitive to the information provided as context. We investigated whether retrieving clinically relevant historical patients provides high quality, patient-specific context that improves clinical prediction. Using MIMIC-IV v2.2, we evaluated prolonged hospital length of stay of seven days or longer (LongLOS) and intensive care unit transfer after a 24-hour observation window (ICUTransfer). A clinical foundation model generated longitudinal embeddings to retrieve similar patients. Gemma-4 26B and Nemotron-3-Super 120B remained frozen during inference. On 4,000 held-out admissions per task, we compared inference from the target patient's documentation alone, from that documentation with similar patient outcomes, and from that documentation with full similar patient records and outcomes. Longitudinal embedding retrieval achieved the highest positive-query precision at five among the evaluated retrievers, reaching 0.490 for LongLOS and 0.433 for ICUTransfer. With full similar patient context, Gemma and Nemotron achieved area under the receiver operating characteristic curve (AUROC)/area under the precision-recall curve (AUPRC) values of 0.741/0.393 and 0.740/0.396 for LongLOS and 0.831/0.446 and 0.827/0.419 for ICUTransfer, respectively. Both models improved over inference from patient documentation alone on both tasks. Full context provided additional gains over similar patient outcomes alone for ICUTransfer and smaller gains for LongLOS. These findings show that relevant historical patient records provide useful case-level context for LLM clinical prediction.

---


### 12. [Tool Use and Reasoning are Key to Weight Space Programming with Open-Weight LLMs](https://arxiv.org/abs/2612.27474)

**<font color=#1a73e8>作者：</font>** Martin Krüger, David Exler, Markus Reischl 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Recent research has added another skill to the list of Large Language Model (LLM) capabilities: Weight-space programming (WSP). WSP describes the act of an LLM directly reading, editing, and writing the weights of neural networks. This new paradigm opens new options in the field of deep learning. While frontier models have demonstrated WSP capabilities across multiple applications, a broad assessment of open-weight models on WSP is still missing. Our experiments entail network understanding, repairing, and writing tasks and cover 14 open-weight models with sizes between 30B and 550B parameters. We find no model that performs well across all evaluated WSP tasks. Besides some models that stand out for individual tasks, we find two key points that are essential to WSP capabilities in Large Language Model (LLM): 1. Offloading parts of the evaluation process to external tools substantially improves performance. 2. Large Language Model (LLM) finetuned for reasoning can achieve strong results, especially given a large token budget, often by performing extensive intermediate calculations.

---


### 13. [Algorithmic Stability of LTL Safety Specification Mining for LLM Agent Runtime Monitors](https://arxiv.org/abs/2612.27492)

**<font color=#1a73e8>作者：</font>** Ruiyang Zhang  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Passive mining of Linear Temporal Logic (LTL) invariants from benign agent trajectories is the prevailing paradigm for constructing runtime safety monitors in LLM agent systems. This paradigm is known to leave large fractions of injection attacks undetected, but the cause of this coverage gap has not been formally characterized: is it algorithmic instability (the mined specification changes with small perturbations to training data) or distributional shift (attacks use tool patterns structurally absent from the benign training distribution)? We adapt the algorithmic stability framework of Bousquet and Elisseeff (2002) to LTL specification mining over finite template families. We prove that unanimous LTL mining is beta-stable with beta <= K_b/K, where K is the template cardinality and K_b is the number of templates with positive benign firing probability, and that E[beta] decays exponentially with training size n. This is a distance between selected rule sets, not a loss-based uniform stability, and yields no generalization bound. Empirically on 147 AgentDojo benign trajectories and K = 8 templates, leave-one-out beta reaches 0 at n = 147, and coverage varies by only 0.003 across a 10x increase in training size. Our main empirical result is a decomposition of the coverage gap. Because every template in our family requires at least two tool calls to fire, and 59.3% of the injection attacks are shorter than that, no family of this form can exceed 40.7% injection coverage: the dominant term is a limit of the specification language, not of the mining algorithm or the benign data. Against that ceiling, unanimous mining reaches 27.3% and Consensus Mining (CMine) 45.5% on the form-reachable subset. Our template family was derived from the attacks it is evaluated on; under a held-out protocol the re-derived families detect no injections, so in-sample figures are upper bounds.

---


### 14. [Robustness Evaluation of LLMs Unlearning: An Empirical Study of Forgotten Knowledge Recovery with RECAP](https://arxiv.org/abs/2612.27494)

**<font color=#1a73e8>作者：</font>** Uyen N. Le-Khac, Golnoush Abaei, Hieu Thao Nguyen 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) unlearning seeks to remove targeted knowledge from trained models. However, existing evaluations often assess forgetting under benign conditions, leaving robustness to adversarial recovery unclear. We introduce RECAP (RECovery via Adversarial Probing), a systematic robustness evaluation protocol covering seven black-box attack methods and three prompting strategies across recall-based and recognition-based recovery. Our empirical study with RECAP shows that black-box adversarial probing can recover knowledge deemed forgotten under standard evaluation. Our experiments span five backbones and seven unlearning baselines, covering 252,000 instances from TOFU, a question-answering benchmark for targeted knowledge forgetting, and 1,072,980 instances from WMDP, a multiple-choice benchmark for hazardous knowledge unlearning. On TOFU, adversarial probing increases ROUGE-L by 21.6% and USECS by 26.7% relative to benign evaluation, while WMDP forget-set accuracy increases by 19.6%, shifting from below to above random matching. We further observe that instruction-tuned backbones are more susceptible to adversarial recovery than base models, and that several unlearning methods, particularly SimNPO and UNDIAL, remain vulnerable under black-box probing. We also propose Step Jailbreaking, a new attack template that achieves the strongest recognition-based recovery on WMDP. Overall, RECAP reveals vulnerabilities overlooked by benign evaluation, highlighting the need for robustness evaluation in LLMs unlearning.

---


### 15. [Beyond Object-Centric Explanations: A Mechanistic View of Spatial Reasoning in Vision-Language Models](https://arxiv.org/abs/2612.27517)

**<font color=#1a73e8>作者：</font>** Jie Cai, Jingcheng Niu, Cong Wang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We peek into the inner workings of vision-language models (VLMs) and provide a mechanistic account of how they perform spatial reasoning, a foundational yet little-understood capability. Building on these insights, we control, head by head, how much of the image the model sees, cutting the visual KV cache to less than 30% of its full size without losing accuracy. Through region-level interventions on positional encodings and attention flow, we reveal distinct contributions of target-object positional encodings and background-token interactions across the vision encoder (VE) and the large language model (LLM). Interactions among background tokens supply the spatial context needed for reasoning, and the LLM reads this information through sparse, specialized attention heads. Across different VLMs, restricting the selected 2.4-19.6% of heads to background-only or target-only visual access preserves near-full accuracy. Building on these findings, we propose a head-specific visual KV compression method, which keeps the complete visual context for the identified background heads and compresses the visual KV for the remaining heads instead of applying the same token budget to every head. Our method maintains accuracy on both spatial reasoning and general vision-language benchmarks while retaining less than 30% of visual KV entries. Our results provide insights into the spatial reasoning mechanisms in VLMs that directly translate to more efficient inference. Code will be made publicly available at this https URL upon acceptance.

---


### 16. [Penro Loop: The Endless Ascent Inside a Finite Context Window](https://arxiv.org/abs/2612.27532)

**<font color=#1a73e8>作者：</font>** Xiangjin Xie  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> In a standard agent loop, context grows continuously as a task progresses. Even with prefix KV caching, repeatedly reading an expanding history incurs steep inference cost. Enlarging the context window only postpones capacity exhaustion, while compressing longer histories into a bounded summary risks losing critical details. Moreover, irrelevant or superseded history can interfere with reasoning, so a longer context does not necessarily improve quality.
We introduce Penro Loop, a training-free context self-management method enabling the task-executing model to combine task semantics with inference cost, autonomously deciding when to organize context, what to retain, and when to recall original text via a multi-level summary directory.
Across our two primary models, Penro Loop raises aggregate multi-turn data-analysis accuracy at 128K from 69.0% to 70.3% while cutting cost by 19%, and lifts average multi-stage software engineering score at 272K from 0.773 to 0.893 while cutting cost by 41%. At 1M, Penro Loop answers 16 and 15 more questions correctly across a continuous 145-question session on the two primary models while reducing cost by 93% and 86%. Across all four primary 1M runs (two data-analysis sessions and two software migrations), total cost drops by 90%.
Cross-window experiments show that on both models evaluated across all three windows, Penro Loop achieves its highest data-analysis score at 272K. On the lightweight model DeepSeek-V4.1-Flash in the 1M 145-question setting, the default threshold scores lower on average than the native policy; doubling the threshold raises the three-run mean from 55.7 (Native) to 58.3 correct answers while lowering average cost by 24%. Code and the frozen paper release (v1.0-paper, preset paper-v1) are available at this https URL.

---


### 17. [IsoExec: Eliminating Training-Inference Mismatch in LLM Reinforcement Learning Systems](https://arxiv.org/abs/2612.27534)

**<font color=#1a73e8>作者：</font>** Alexander Jiang, Han-Ju Chen, Jia-Wei Jiang 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In reinforcement learning (RL) systems for large language models, the trainer and inference engine can compute different token log-probabilities despite identical weights, prefixes, and scoring settings. Prior work shows that eliminating this training-inference mismatch can improve training stability and model quality. We present IsoExec, a deterministic execution system that produces bitwise-identical model outputs across training and inference runtimes, even with different execution configurations. The key idea is to explicitly express a model's numerical requirements as scheduling constraints. IsoExec partitions the model into regions. Each region contains contracts that specify its data types and require its outputs to be bitwise invariant to execution choices such as batching and sharding. Any compute schedule that meets these contracts preserves every output bit across executions. IsoExec selects an efficient schedule for the target hardware and workload, leaving numerics-neutral choices such as placement and pipelining free to each runtime. We implement IsoExec as a model library that enforces each region's contracts through a verified schedule shared by training and inference. We integrate IsoExec into the RL frameworks SkyRL, veRL, and Slime. On Qwen3.5, Qwen3.8, DeepSeek-V4.1-Flash, and GLM-5.3-Flash, IsoExec achieves zero mismatch with end-to-end throughput comparable to that of native implementations. With a shared numerical schedule, IsoExec also produces bitwise-identical log-probabilities for BF16 models across NVIDIA Hopper and Blackwell GPUs.

---


### 18. [What Did You Retrieve? Recovering Query Routing from Shared RAG Vector Indices](https://arxiv.org/abs/2612.27538)

**<font color=#1a73e8>作者：</font>** Hongming Fei, Zeming Fei, Siddhant Dash 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Production retrieval-augmented generation (RAG) systems may share read-only vector indices across co-located workers to reduce memory duplication. We show that this sharing exposes query-dependent approximate nearest neighbor (ANN) routing through shared physical pages. A co-resident process with read access to the same index can use Flush+Reload to recover retrieval identity without observing the query, embedding, retrieved text, or generated response.
We uncover a granularity hierarchy with a consistent spatial-temporal asymmetry. \textbf{Set narrowing} recovers the spatial footprint, identifying the active partition or unordered IVF probe set, and is the more robust channel: on unmodified Qdrant and Milvus deployments, it recovers routed partitions or shards at 0.98 to 1.00 top-1 accuracy, and on an enterprise corpus it recovers query department at 0.97 from a single retrieval. In contrast, \textbf{order pinning} uses first-touch timing to identify the winning IVF cell, reaching 0.33 top-1 from a single traversal, but degrades under co-resident concurrency and serving parallelism. Without a synchronized query window, spatial region decoding remains possible, while designated-victim attribution closely tracks traffic share.
The same asymmetry governs defense cost. Randomizing IVF scan order suppresses the temporal order signal at 2.5\% latency overhead while preserving the returned top-$k$. Hiding spatial routing instead requires query-independent coverage, incurring 14$\times$ to 69$\times$ end-to-end latency in our measurements. Shared ANN indices therefore create an access-pattern privacy boundary that must be considered alongside the memory savings of physical index sharing.

---


### 19. [Mobilizing Patient Outcome Analysis by Small Language Models](https://arxiv.org/abs/2612.27546)

**<font color=#1a73e8>作者：</font>** Ibra Niang, Yu Wu, Franck Dernoncourt 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Small language models (SLMs) offer a promising foundation for privacy-preserving and resource-efficient mobile health systems, but processing lengthy clinical records can still impose substantial memory, latency, and energy costs. We develop and evaluate an efficient clinical inference pipeline that reduces the amount of patient-note context while preserving information relevant to patient outcomes. We compare full-note processing, position-based head-tail truncation, and task-aware clinical evidence selection for mortality, 30-day readmission, and ICU length-of-stay predictions. The system leverages three 4B SLMs under zero-shot prompting, in-context demonstrations, and supervised fine-tuning and jointly measures predictive performance, retained context, end-to-end inference latency, throughput, peak memory, and GPU energy. Our task-aware selection reduces note context by 63-91%, substantially reduces peak inference memory, and improves performance in general, while the improvements vary across tasks and adaptations. Our system-level evaluation also shows that context reduction alone does not guarantee efficient deployment: lightweight lexical selection can reduce inference cost, whereas semantic selection overhead can outweigh the savings from processing fewer tokens. Comparisons with 27B-32B models further show that increased model scale does not consistently improve outcome performance under matched adaptation settings. These findings identify context allocation and selection overhead as important systems-level design considerations for deploying SLM-based clinical decision-support workloads on resource-constrained health platforms.

---


### 20. [acumen: optimizing package-specific agentic skills](https://arxiv.org/abs/2612.27552)

**<font color=#1a73e8>作者：</font>** Pau Badia-i-Mompel, Severin Dicks, Tim Treis 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> General-purpose coding agents can use written instructions (agent skills) to acquire package-specific knowledge without modifying model parameters. It remains unclear whether most available skills improve agent performance on relevant tasks or whether agents even decide to load them. Here, we introduce acumen, a framework for developing and optimizing package-specific skills through iterative, quantitative evaluation across agent models. acumen measures task success, skill loading, and execution cost on curated tasks and iteratively refines instructions using feedback from agent failures, optionally supported by wiki-style long-term memory. The best-performing version is selected using validation tasks, evaluated on held-out test instances, and can be distributed with the package. We applied acumen to decoupler, a Python package for enrichment analysis of omics data. We generated and optimized skills independently using Claude Fable 5.1 and GPT-6 Astra, and evaluated them across seven agent models from Anthropic and OpenAI. Skills generated from the codebase with a single prompt, without further optimization, provided no significant improvement over the no-skill baseline. In contrast, skills optimized using Claude Fable 5.1 increased mean held-out task success across models from 54% without skills to 93% and the mean skill loading rate from 45% with unoptimized skills to 85%. Optimization improved performance across all seven models and both providers without increasing the mean cost per agent run. Outcomes depended strongly on the optimization model, with skills optimized using GPT-6 Astra achieving mean held-out task success of only 62% and a mean skill loading rate of 56%. These findings establish acumen as a framework for generating, empirically validating, and distributing package-specific agent skills that improve agent reliability when using specialized scientific software.

---


### 21. [Refit: LLM-Driven Adaptation of MAPF Algorithms to New Agent Models](https://arxiv.org/abs/2612.27557)

**<font color=#1a73e8>作者：</font>** Eyal Weiss, Yulun Zhang, Philip Huang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Multi-agent path finding (MAPF) algorithms assume agents that occupy one cell, whereas warehouse robots differ in size, occupy several cells and sweep cells as they turn. So far, each new agent model has required adapting the algorithms by hand. In this paper, we present Refit, which automates this adaptation: given an implementation of a MAPF algorithm with one decision function left open and code that models the agents, a large language model (LLM) writes that function inside a fixed evolutionary loop. Refit can in principle build on any MAPF algorithm whose decisions are made by such a function and on any agent model and fleet that the code describes, and the functions it writes can exploit properties of the agents, such as their sizes, that the original algorithm ignores. We applied Refit to several MAPF algorithms and warehouse agent models, one of them held out during development. In every setting, the best planner it produced matches or outperforms the strongest planners available for these agents in success rate, published or adapted by hand; only our tuned hand adaptation of MAPF-LNS2 is stronger, on small fleets. An LLM from a second model family achieves similar success rates per run on average, though lower ones after Refit picks among its runs. Still, these planners leave room for progress: Refit's loop is deliberately constrained and costs tens of dollars per adaptation, and a less restricted search with more time, computation and tokens may go further.

---


### 22. [From Claims to Context: Holistic Information Verification Requires Contextual Signals](https://arxiv.org/abs/2612.27575)

**<font color=#1a73e8>作者：</font>** Emma Kondrup, Islam Eldifrawi, Tong Wu 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Generative AI has dramatically lowered the cost of producing content that is internally coherent and semantically plausible, eroding the discriminative signals on which automated fact-checking has historically relied. We argue that the field's claim-centric default is increasingly mis-calibrated for modern online environments. The context surrounding a claim and its retrieved evidence which includes their temporal grounding, source attribution, and position within web networks, carries information that content alone does not. Therefore, automated systems should consider both the claim itself and contextual signals during information verification. We develop this position along four arguments: first, that (1) machine learning methods should consider the inherent temporal nature of information verification, a process limited by available evidence at the moment of verification. We then argue that contextual signals are useful, (2) broadly, for information verification; (3) particularly, in cases where retrieved evidence supports conflicting judgments of the claim; and (4) for detecting varying degrees of verifiability, ambiguity, and subjectivity in a claim. We find the latter manifests in considerable proportions in a range of popular benchmarks, and outline considerations for designing and evaluating holistic information verification systems based on these insights.

---


### 23. [FlowGuide: Future Motion-Aware Attention with Hazard Anticipation for Monocular End-to-End Driving](https://arxiv.org/abs/2612.27577)

**<font color=#1a73e8>作者：</font>** Mona Mirzaie, Julie Stephany Berrio-Perez, Bodo Rosenhahn  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Despite rapid progress in end-to-end autonomous driving, two questions often remain open for learned driving policies that map camera images directly to actions: what they attend to, and whether they anticipate the motion of other road users. We present FlowGuide, to the best of our knowledge the first monocular end-to-end driving model to guide attention and anticipate hazards with predicted future optical flow, without LiDAR, multi-camera setups or language models. Unlike prior methods that consume observed flow as an input or auxiliary task, FlowGuide forecasts multi-scale future flow and trains its spatial attention towards where motion is about to change. From the same flow prediction it derives a hazard signal, which an inference-time arbitration mechanism uses to trigger early braking. In closed-loop CARLA evaluation on the LAV routes, FlowGuide raises the driving score of its backbone by 28% and the infraction score by 24%, with 57% fewer collisions with moving actors and 63% fewer with cyclists. It shows the smallest deviation from its expert's driving performance among the compared imitation agents. With the same settings, it also outperforms the baseline on Longest6 by 24% in driving score. Ablations attribute the gain to anticipation rather than to the flow as an extra signal. Feeding the observed flows to the backbone as input degrades driving, and supervising the flow head on observed instead of future frames removes the gain. Attention guided by the predicted future flow is grounded, covering 4x more of the traffic actors than the baseline's attention and attending, 2 s in advance, to the actor that triggers the expert's braking. Code will be made publicly available.

---


### 24. [SysWeaver: Mining User-space Utilities for Kernel Fuzzing](https://arxiv.org/abs/2612.27584)

**<font color=#1a73e8>作者：</font>** Xinqian Sun, Zijun Hu, Ziyi Guo 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Kernel subsystems are inherently stateful, and traversing their state machines often requires well-formed syscall sequences that satisfy complex temporal and relational constraints. Although a domain-specific language (DSL) such as Syzlang can comprehensively describe individual syscalls, it is limited in expressing meaningful syscall sequences. In contrast, a fuzzing harness written in C/C++ can encode such sequences and their subtle constraints, enabling exploration of deep code paths in a kernel subsystem. But building such harnesses requires domain knowledge and manual effort. Much of the required domain knowledge, however, already exists in the userspace utilities shipped with a kernel subsystem. In this paper, we present SysWeaver, a subsystem-oriented kernel fuzzer that automatically synthesizes high-fidelity harnesses by weaving the kernel-interaction logic embedded in userspace utilities with downstream kernel code. SysWeaver extracts kernel-side manifests and performs LLM- assisted semantic slicing over userspace utilities to recover cross-interface workflows and constraints. It then uses this information to refine a reachability-first harness skeleton into mutation-friendly harnesses. We evaluate SysWeaver on diverse Linux subsystems and representative out-of-tree modules. Across targets, SysWeaver improves code coverage and bug-finding effectiveness over Syzkaller-based baselines and kernel-only harness generation, uncovering 11 previously unknown bugs.

---


### 25. [Uncovering the Agentic Cost of Low-Rank Compression](https://arxiv.org/abs/2612.27611)

**<font color=#1a73e8>作者：</font>** Daniel Agyei Asante, Yang Li  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Low-rank factorization reduces the per-call computation and memory required by large language model (LLM) agents, but its effects on agentic capabilities remain poorly understood. We introduce LACE to systematically evaluate how low-rank factorization affects five agentic capabilities---workflow generation, tool use, complex instruction following, long-context understanding, and interactive real-world application. Experiments with several low-rank factorization methods show that they degrade the evaluated agentic capabilities, with substantial score drops on our long-context understanding and interactive real-world application benchmarks. To investigate these performance drops, we compare the behavior of full and compressed models during multi-turn task execution and find that compressed agents fail to reuse relevant information already available in their interaction history and repeat unsuccessful actions despite error feedback from the environment. To complement this behavioral analysis, we further examine how low-rank factorization affects attention-weight distributions. Our results show that compressed query/key projections shift attention-weight distributions away from those of the full model. We also find that moving a compressed agent's attention weights halfway toward those of the full model during decoding increases its average task progress. Guided by these findings, we investigate whether the performance losses of low-rank compressed agents can be mitigated using recovery strategies, including longer recovery, logit distillation, and AttnAlign, which aims to align the compressed model's attention-weight distributions with those of the full model. AttnAlign improves agent performance in most of the evaluated settings without adding extra parameters or inference-time operations.

---


### 26. [Online Subspace Tracking for Kronecker Preconditioners: Partial-Refresh SOAP and Low-Rank Coupled KL-Shampoo](https://arxiv.org/abs/2612.27616)

**<font color=#1a73e8>作者：</font>** Ethan Smith  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Kronecker-factored optimizers such as SOAP and KL-Shampoo reach lower loss per token than AdamW on language models, but keeping the eigenbases of their Kronecker factors current becomes expensive as layers widen. Because the factors are running averages of gradient statistics and drift slowly, each refresh can start from the previous basis, as practical SOAP already does. We ask how far this reuse extends: from a full basis, to its leading eigenspace, to a low-rank sketch. SOAP keeps Adam's moments in the rotated basis, so every basis change must transport them; coupled KL-Shampoo keeps moments in parameter coordinates and uses the basis only to build whiteners. In FineWeb-Edu pretraining at 124M and 417M parameters, we first confirm the baseline: one-sided SOAP matches tuned two-sided SOAP within 0.003 nats at 417M with 68% fewer optimizer-state bytes and 6.5x lower optimizer time. ProcrustesSOAP, which refreshes only a leading panel of the basis, holds that quality over the full run; its speed advantage appears at widths of 4096 and above, where our evidence is preliminary. Low-rank tracking on both axes degrades inside SOAP but works in coupled KL-Shampoo, where an identity-plus-low-rank whitener acts on every direction and no moments are transported. Coupled KL-Shampoo gives the lowest held-out loss at both scales (0.056-0.057 nats below AdamW), and its one-sided variant stays within 0.005 nats of the dense method at both with 2.5x fewer state bytes. SpikeFlat-KL, its low-rank variant with a factored second moment, stores no d^2 buffer. At 417M, rank 256 finishes 0.039 nats below AdamW (69% of the dense method's gain) with less than half of FP32 AdamW's optimizer state and fewer bytes than BF16 AdamW, and rank 384 finishes within 0.002 nats of tuned two-sided SOAP with 6.5x fewer state bytes; exact state accounting puts rank 512 at 70B-parameter widths 35% below BF16 AdamW.

---


### 27. [MDOBench: A Coding Benchmark for Multidisciplinary Design Optimization](https://arxiv.org/abs/2612.27619)

**<font color=#1a73e8>作者：</font>** Tianyang Huang, Michael A.P. Warner, John T. Hwang  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Multidisciplinary design optimization (MDO) applies numerical optimization to engineering design problems that involve multiple disciplines. MDO problems with moderate to large numbers of design variables are solved using gradient-based MDO workflows. Implementing these workflows requires coding three components: the primal model mapping design variables to the objective and constraints, the derivative model computing the objective gradient and constraint Jacobian, and the overall MDO solution algorithm. Large language models (LLMs) can help reduce this implementation effort, which is a critical bottleneck in the use of these methods. However, no existing benchmark tests LLMs on their ability to implement and solve a broad suite of moderate- to high-dimensional MDO problems. We introduce MDOBench, a benchmark consisting of 66 MDO problems with an LLM-free harness that evaluates submissions using reference implementations that draw on open-source MDO codebases and the engineering literature. The primal model and derivative model are checked against the reference implementations, and candidate MDO solutions are checked by testing the first-order necessary conditions using reference-implementation gradients, circumventing the need for full lists of local minimizers. The problem suite has a modular design in which 98 human-verified reusable components compose to form 50 models that in turn yield the 66 optimization problems. We propose two scores: a leaderboard score based on task completion and runtime of generated code relative to the reference and an efficiency score comparing runtime relative to the fastest correct generated submission using a Dolan-Moré performance profile. The highest coding-agent leaderboard score on the optimization tasks was 64.7 out of 100. With the paper, we release the harness, the problem suite, and a review website. Website: this https URL

---


### 28. [Challenges and Solutions: Scaling LLM-Native Generative Retrieval to Large-scale In-Feed Recommendations](https://arxiv.org/abs/2612.27628)

**<font color=#1a73e8>作者：</font>** Wenhan Gao, Sourabh Kulkarni, Shubhanshu Mishra 等 21 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Recent successes of large language models (LLMs) and reasoning models have inspired LLM-native generative retrieval, leveraging their language and reasoning capabilities. Such a model first tokenizes items and users as semantic IDs (SIDs), grounds them in language, then learns the recommendation system itself: what items and users are, and why they interact. As the backbone remains a LLM, it can also emit a rationale before the SIDs it recommends. Reasoning recommendation models have therefore attracted attention. We report on this approach for large-scale In-Feed Recommendations (IFR), describing three challenges and solutions. First, inference-time reasoning narrows exploration: a single rationale conditions the entire beam and collapses retrieval diversity, costly on IFR where user interests are highly diffuse. We show reasoning data retains its meaning when used as recommendation foundation rather than emitted at inference. Second, because the model is trained on logged sequences, serving reproduces the training data's temporal distribution, biasing toward old items for returning users with older histories. We solve this by conditioning SID generation on a recency token, guiding the model toward current items. Third, the SID corpus is not fixed. New items arrive continuously, leaving a trained model biased toward SIDs seen in training and weak on new items; we address this with incremental training via rolling-window masked sequence updates.

---


### 29. [Predictable Output Harmonics When Key Quantization Breaks RoPE Shift Invariance](https://arxiv.org/abs/2612.27635)

**<font color=#1a73e8>作者：</font>** Zhenyu Feng  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Rotary position embeddings (RoPE) make attention invariant to global position shifts in exact arithmetic. We show that key quantization can break this invariance in a mathematically predictable manner, producing structured harmonics in language model logits. We derive spectral selection rules governed by quantizer symmetry rather than bit width, enabling predictions of harmonic migration, phase evolution, and selective cancellation.
We investigate these predictions across eight language models spanning four model families, 0.6B to 7B parameters, and four input domains. In exploratory six-model experiments, transcribed from stage summaries whose raw curves are still being audited, the first two harmonics follow both predicted migration directions under all 48 experimental conditions, with 97.9% (282/288) agreement across the first six harmonic orders.
Controlled interventions demonstrate harmonic controllability and nonlinear generation of higher-order harmonics from fundamental perturbations. We further prove that changing the quantization coordinate frame restores position-shift invariance in exact arithmetic at unchanged cache storage cost, while distinguishing positional stability from prediction fidelity.
Our findings establish a mathematical link between quantizer geometry and model output spectra, providing a framework for predicting, controlling, and diagnosing quantization-induced positional errors.

---


### 30. [Structure Before Scale? Exploratory Evidence on Formatting User Interaction Histories for LLM-based Generative Retrieval](https://arxiv.org/abs/2612.27648)

**<font color=#1a73e8>作者：</font>** Shubhanshu Mishra, Sourabh Kulkarni, Wenhan Gao 等 21 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) can be adapted to recommendation by fine-tuning directly on user interaction histories (UIHs), yet UIH serialization is usually treated as incidental. On Feed Recommendations, keeping the model, semantic IDs (SIDs), and training recipe fixed and changing only the UIH format lifts exact Recall@400 by up to 69.6% on photo and 32.7% on video posts. Five takeaways emerge: recency tokens help; media type is the largest single improvement; tagging every action gives the best semantic recall at slightly lower exact video recall; removing apparently weak events hurts; and longer or broader histories add little. In a matched comparison, supervising only new interactions further improves exact Recall@400 by 34.3%. These results motivate a structure-before-scale hypothesis: fix what the model sees before scaling what it sees.

---


### 31. [Energy-Efficient LLM-Based Decompilation via a Two-Stage Pipeline on Constrained Hardware](https://arxiv.org/abs/2612.27649)

**<font color=#1a73e8>作者：</font>** Rodolphe Picot, Ahmad Shahnejat Bushehri, Felipe Gohring de Magalhães 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Recent advances in large language models (LLMs) have enabled substantial progress in decompiling binary executables. Yet, current approaches remain highly resource-intensive and mainly target single-function programs. In this work, we present a lightweight two-stage decompilation pipeline designed to operate on constrained hardware while extending LLM-based decompilation to multi-function programs. We construct a new dataset of synthetic yet structurally diverse C programs and their corresponding assembly code, generated using two distinct LLMs to enforce a deliberate distributional shift between the training and testing data. Our system relies on a fine-tuned 7B-parameter model for primary decompilation and a secondary, inference-only 24B-parameter correction model for targeted compilation-error repair, enabling efficient processing under strict memory and compute constraints. To enable a direct comparison with prior work, we adapt the LLM4Decompile framework for multi-function settings by automatically reconstructing unified headers while preserving cross-function dependencies.
Experimental evaluations using AST similarity, lexical similarity, compilation rate, and execution similarity show that our method achieves competitive structural and textual fidelity while surpassing LLM4Decompile baselines in compilation and execution success, despite operating on commodity-class hardware. Moreover, we demonstrate that our approach reduces energy consumption by 85% compared to existing refine-based methods, making it highly suitable for sustainable deployment in resource-constrained environments.

---


### 32. [SkipBand: Training VLMs on Questions That Are Hard, but Not Too Hard](https://arxiv.org/abs/2612.27653)

**<font color=#1a73e8>作者：</font>** Shahrzad Esmat, Sriram Chakaravarthy, Kiran Byadarhaly 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language models show an impressive ability to interpret images and text together, and reinforcement learning with verifiable rewards strengthens it on tasks whose answers can be checked. Selectors that estimate each question's difficulty from sampled responses must generate responses to the whole pool before training begins, which in our setting costs a fifth as many generated responses as the training run itself. UFO-RL avoids this cost by ranking questions in one forward pass, by the model's confidence in the correct answer, and it trains on the questions nearest the pool's mean confidence, based on the assumption that questions of intermediate difficulty are the most useful. We apply this score to visual multiple-choice questions but train on a different part of the ranking. UFO-RL trains on the middle of the ranking, whereas SkipBand skips the questions the model is least confident on and trains on the band of questions that comes next, questions that are hard for the model but not the hardest. We train Qwen3-VL-8B-Instruct on 1,000 of 3,023 perception questions about DOCCI photographs, with the same number of training steps for every selection, and test it on held-out DOCCI questions and on 691 held-out geometry problems that never enter training. On DOCCI, where the untrained model scores 38%, SkipBand skips the 500 questions the model is least confident on and reaches a mean accuracy of 49.9% across three runs, against 47.4% for random selection and 48.8% for the 1,000 questions the model is least confident on. In a single run it is 2.82 points above a band of the same size around the pool mean, as in UFO-RL. On geometry it reaches 84.5%, against 83.2% for random selection, and it has the highest mean accuracy among the selections of the same size on both holdouts. Applied to a pool of 5,808 geometry questions, the same rule scores 0.98 points above random selection.

---


### 33. [Phase-MoE: A Co-Design to Bound the Expert Explosion in Block Diffusion Language Models](https://arxiv.org/abs/2612.27657)

**<font color=#1a73e8>作者：</font>** Van-Hoan Trinh, Vincent Pauline, Stefan Bauer  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Block diffusion language models (BDLMs) generate blocks autoregressively and use bidirectional attention to denoise the tokens within each block in parallel. A standard way to increase model capacity is to use a mixture of experts (MoE).
During block decoding, the router selects experts separately for each token. Although each token uses only a few experts, the tokens in a block can collectively activate most of the expert pool. This phenomenon is known as Expert Explosion. Loading the weights of these experts from high-bandwidth memory (HBM) into on-chip SRAM can make decoding memory-bound. Under continuous batching, requests also differ in content and denoising phase, which further limits the reuse of expert weights across requests. We show that, even when each request uses few experts, requests decoded together can activate nearly all the routed experts in a layer.
In this work, we coordinate expert routing and request scheduling using a block's denoising phase, defined by its number of masked tokens. During training, Phase-Constrained MoE restricts the experts available to the router by denoising phase, while keeping routing unrestricted during compute-bound prefill. At inference, the Phase Scheduler groups requests at nearby denoising phases, allowing tokens from different requests to reuse the same expert weights. Under continuous batching, our recommended Phase-MoE (Top-128) preserves generative quality while reducing distinct expert activations by 44.9%, cutting MoE kernel latency by 31.8%, and increasing end-to-end throughput by 7.3% over unconstrained FCFS serving (12.8% over matched-checkpoint FCFS); tightening the pool to Top-96 extends these gains to 56.2%, 38.5%, and 8.3% (13.3% over matched FCFS), respectively.

---


### 34. [Streaming Contextual Biasing for On-Device Speech LLMs](https://arxiv.org/abs/2612.27663)

**<font color=#1a73e8>作者：</font>** Mohammad Sadegh Rasooli, Chao-Wei Huang, Suwon Shon  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Prompt-based contextual biasing, which gives a speech large language model (speech LLM) a list of relevant names in its prompt, improves automatic speech recognition, but current models are too large and too slow with long lists for devices such as wearables. We bring prompt-based biasing to a small streaming speech LLM through two parallel efforts. For accuracy, biasing supervised fine-tuning (SFT) on lists that mix true entities with many distractors is followed by biasing-aware reinforcement learning (RL) that rewards the right list entries and penalizes wrong ones. For efficiency, batch-shared lists let training utterances share one list, masked list attention exposes the list to only a few decoder layers, and a train-free per-step top-k retrieval keeps only the best-matching entries visible at each step. With 1000-entry lists, the model reduces word error rate (WER) by 10% on six public test sets, with 69% fewer entity-word errors, and by 46% on non-public test sets with each user's contact list, all relative to non-biasing baselines. On device with 4-bit weights, top-k retrieval makes each decoding step 1.9x faster than attending to the whole list, and without a list, the model stays within 0.2 WER points of a model trained without lists.

---


### 35. [Governing an AI-Built Evaluation: A Controlled Study of the audit-xls Agent Skill](https://arxiv.org/abs/2612.27668)

**<font color=#1a73e8>作者：</font>** Gregory M. Ruddell  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> As AI coding agents take on more implementation work, the engineer's main task shifts from writing code to specifying behaviour in advance and demonstrating that it was achieved. This report describes a 13-stage, protocol-driven methodology that applies established systems-engineering, verification-and-validation and experimental controls to AI-built systems under continuous human authority, with evidence and written human authorization required at each major transition. The methodology is demonstrated in SKV-01, a controlled evaluation of Anthropic's published financial-spreadsheet auditing skill (audit-xls). An AI implementation agent built the evaluation system, including a separately implemented ground-truth oracle, mutation-tested deterministic scorers and a budget-controlled sandbox. Separate-context AI-assisted review, simulated runtime qualification and live testing each exposed defects that earlier layers had missed, including a client option that silently removed the skill from every request. The experiment used 36 runs with Claude Sonnet 5.5 in 18 matched pairs over six synthetic workbooks, with the same auditing prompt in both configurations. Detection and localization were at ceiling in both configurations. Verified structured diagnosis was lower with the skill (15/18 against 18/18), from three classification failures; two of them, on the same planted defect, meet the pre-specified criterion for a reproducible failure. Mean API cost per run was 25.2% higher and mean run time 14.0% longer with the skill. Under the tested conditions, the skill-enabled configuration showed no measured benefit, at higher cost, and the author judged further skill optimization unjustified. The small corpus, ceiling effects and client-side delivery differences limit wider conclusions; independent reproduction and blinded adjudication of unmatched findings remain outstanding.

---


### 36. [Zero-Shot Document Image Quality Assessment from a Vision-Language Model's Internal States](https://arxiv.org/abs/2612.27669)

**<font color=#1a73e8>作者：</font>** Gwang Gook Lee, Jay Mohta, Kenan Emir Ak 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Document Image Quality Assessment (DIQA) estimates how readable a captured document page is. Existing methods score the image itself, with handcrafted features from the pixels, a quality regressor trained on labels, or a vision-language model (VLM) prompted to rate the image. Instead of scoring the image, we ask the model to read the page and judge the reliability of that transcription from the model's own internal signals as it generates it. We hypothesize that a VLM asked simply to transcribe a page already encodes how readable that page is. One normal transcription pass yields per-token output confidence, image attention, and layer-wise signals, each reduced to one score per image, with no quality head trained, no labels at inference, and no rating prompted. We evaluate on SmartDocQA, choosing every configuration on a small labeled development split and building the readability label from three current open-weight readers. Pooling all test images, the model's output confidence over its first 128 generated tokens reaches a Spearman correlation of 0.77, above the same model's prompted quality rating (0.45) and close to a frontier model's rating (0.73). An equal-weight average of four internal signals reaches 0.86. Across six open models, output confidence is the most stable signal (0.65 to 0.81). We also find that the OCR-accuracy label shipped with the benchmark was produced by OCR engines run when it was released in 2015, and every zero-shot method, ours and prompted ratings alike, scores low against it (SRCC 0.23 to 0.46). Current readers recover more than half of the text on pages the shipped label scores zero, so we re-ground the label on current readers.

---


### 37. [PhysOne 1.0: Geometry-Aware Attention and Mixture-of-Experts for Physics Foundation Model](https://arxiv.org/abs/2612.27674)

**<font color=#1a73e8>作者：</font>** Jiashan Gao, Kaifeng Jiang, Ruijie Wang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Training a single neural simulator across engineering domains is difficult because both the geometry and the governing equations vary across tasks. We introduce PhysOne, a sparse neural operator that shares geometric representations across domains and uses specialized experts for physics-dependent transformations. A continuous encoder represents each computational point using its coordinates and the available geometric, material, boundary, and operating-condition data. Multiscale attention captures interactions between points using relative position, orientation, and neighborhood structure. A top-$k$ router combines local features with a global summary of the geometry to select experts at each point. A shared expert and cross-physics memory connect the tasks, while task-specific decoders recover fields with different physical meanings and dimensions. We evaluated the model in aircraft aerodynamics, vehicle crash dynamics, metamaterial acoustics, and automotive electromagnetics. The best relative $L_2$ errors of PhysOne were 0.0645 for AirCraft, 0.0042 for Car-Crash, 0.0160 for Helmholtz, 0.0157 for the electromagnetic near field, and 0.0047 for the far field. Project page: this https URL

---


### 38. [Pantin: Predicting 3D Articulations From Continuous Representations](https://arxiv.org/abs/2612.27679)

**<font color=#1a73e8>作者：</font>** Louis Martinez, Maks Ovsjanikov  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Predicting the kinematics of objects from a single static pose is an ambiguous problem. When it stands still, a closet door may slide or swing. Recent methods resolve this ambiguity with the semantic knowledge of Vision-Language Models (VLMs), which look at the objects through rendered views. In this paper, we ask how much of the articulated structure can be recovered from 3D geometry alone. To address this question, we present Pantin, an encoder that sees motion only during training, through a contrastive objective on two poses of the same object. Two points that move together get similar features, while the features of two parts drift apart with the number of joints between them. At test time, Pantin derives all the kinematic properties of an object from a single static shape. Features are clustered to recover the articulated parts, joints are read from a predicted twist field, and motion limits from a barrier function that can be plotted and inspected. Given the number of parts, Pantin recovers parts more accurately than geometry-only baselines on three benchmarks, and competes with VLM-guided models on this task. On nested moving parts, it captures the kinematic structure more accurately than both. Pantin also generalizes to real-world data such as back-projected Gaussian splats without retraining, and its features split an object into finer parts along its kinematic chain.

---


### 39. [TurboReflect: Infrastructure Optimization for Efficient Agentic Reflection](https://arxiv.org/abs/2612.27680)

**<font color=#1a73e8>作者：</font>** Ruixuan An, Zeyu Zhang, Xinxin Tang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Agentic reflection improves the reliability of large language models (LLMs) by chaining generation, feedback, and refinement stages over a shared context, while multiplying their inference cost. However, efficient agentic reflection faces two coupled challenges: inference engines run each stage as an independent request, causing redundant prefill of the shared context, and accelerating redundant decoding under KV cache quantization incurs deployment-dependent verification time over this context that can cancel its gains. We propose TurboReflect, a training-free, model-agnostic system that accelerates each reflection program as one unit. For the first challenge, program-level context reuse resumes each later stage from its predecessor's KV cache in place, KV cache quantization fits more resident contexts, and locality-aware prefill-decode (P/D) disaggregation favors the instance that holds each stage's context, within a relative decode-latency budget {\delta}. For the second, adaptive draft length sets draft lengths from verification times measured on the deployment. Evaluated on offline batches over an internal agentic benchmark, LongBench-Internal, across four models spanning latent, grouped-query, and hybrid attention, TurboReflect reduces cost by up to 3.1x and decode latency by up to 5.2x relative to vLLM, and reduces cost by up to 2.7x even when vLLM enables its native speculative decoding, KV cache quantization, and P/D disaggregation, while preserving overall task performance.

---


### 40. [NuXS: Efficient Execution of Adaptive-Compute MoEs](https://arxiv.org/abs/2612.27681)

**<font color=#1a73e8>作者：</font>** Philipp Guevorguian, Armen Aghajanyan, Akshat Shrivastava  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Mixture-of-experts (MoE) transformers scale model capacity without a proportional increase in active parameters. Standard top-K routing assigns K experts to every token, but growing evidence favors adaptive routing, which allocates computation according to the input. With adaptive routing, wall-time savings lag even further behind FLOP reductions than in standard MoEs. Existing MoE systems still schedule work for every routing slot, even when a token selects a zero-output null expert. We introduce (1) null-cycling, which converts pretrained MoEs to adaptive computation by initializing a single additional router row per layer; (2) null-aware training and inference kernels that process only real routes while preserving static shapes for CUDA Graph replay; and (3) null-aware expert parallelism that balances real routes across devices and excludes null assignments from communication. Compared with all-real top-K routing, 50% null assignments reduce MoE layer latency by 35.2% in training at 32K tokens and by 34.1-39.6% in FP8 and 39.3-43.6% in BF16 when serving 16 or more tokens, against a FLOP ideal of 43.6%. At sequence lengths of 4K tokens or more, our serving layers realize a median of 87-90% of the FLOP-ideal null saving across 71 FP8 layer shapes (10 public models) and 91-95% across 73 BF16 layer shapes (12 public models). On a 35B MoE at a 75% null target, calibrated null-cycling reaches a next-token prediction (NTP) loss of 0.49 after 1,000 steps of continued training, against 0.90 for a zero-initialized null row; at a 50% target, null routing matches continued top-8 training at 0.46 with about half the real routes. Our methods thus make adaptive computation practical for pretrained MoEs, turning the added sparsity into wall-time savings in training and serving.

---


### 41. [PRISM-DS: Closing the Task-Profile-to-Skill Loop for Data-Science Agents](https://arxiv.org/abs/2612.27692)

**<font color=#1a73e8>作者：</font>** Fan Shu, Yite Wang, Ruofan Wu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) have enabled automating end-to-end data-science pipelines, yet robust solutions still require aligning modeling choices with the data, the evaluation metrics, and task-specific challenges. Existing agents often lack explicit diagnostic mechanisms; instead, they rely on parametric memory or external resources that are weakly tied to the problem. This often results in generic or misaligned designs. To bridge this gap, we propose PRISM-DS, a framework that closes the loop between profiling and skill retrieval. PRISM-DS employs a profiler to extract structured task characteristics, which serve as queries for an LLM retrieval agent. PRISM-DS then searches a taxonomy-aligned knowledge base of 4,421 curated skills distilled from 1,504 medal-winning notebooks, with optional web tools. These retrieved skills guide initial solution generation. During block refinement, the retrieval is performed again by combining the task characteristics with the stage specific pipeline to obtain stage-targeted skills. To ensure reliable candidate selection, we further integrate fixed-split validation and submission verifier. On DSBench with GPT-5, the core loop alone achieves 62.48% RPG, while the full system reaches 64.01%, compared with 54.99% for the strongest baseline under matched CPU-only solution budgets. The full system also reaches 48.38 on DareBench modeling tasks and secures medals on 52.94% of MLE-Bench-Lite tasks, versus 35.29% for the strongest baseline in our matched-budget comparison.

---


### 42. [Do LLM Judges Agree With Experts? An LLM-as-a-Judge Audit of Medical AI Agent Benchmarks](https://arxiv.org/abs/2612.27710)

**<font color=#1a73e8>作者：</font>** Rohith Reddy Bellibatlu, Manpreet Singh, Rahul Joshi  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Language-model coders that score research documentation are often validated against a few human labels. We ask whether agreement between two coders is matched by agreement with expert assessments. Two coders from different model families scored 44 action-taking clinical agent benchmarks on MedAgentCheck, a 25-item checklist with eleven agent items. Each benchmark-item pair (a cell) took the lower of the two coders' levels, the resolved level, and a level counted only if its quotation was found in the benchmark's documents. On cells that experts had labelled for two published instruments, mostly for non-medical benchmarks, the coders agreed with each other (kappa 0.71 on ABC, weighted kappa 0.76 on BetterBench) more than with the experts (0.25 to 0.29 and 0.45 to 0.52). The coders shared one packet of documents, prompt and item wording, which the experts did not, so this post hoc comparison cannot show which labels are correct. The agent items have no expert labels. On 13 static benchmarks, where any credit for six agent items is false, the resolved rule with a substitute second coder credited 13 of 78 cells (16.7 percent), and 5 of 65 (7.7 percent) without one item credited on dataset provenance, an exclusion made post hoc. Under two scoring rules, 60 to 75 percent of the cells of agent items A1 to A10 were at least partly reported and 5 to 12 percent fully. MedAgentCheck is exploratory; its screening utility is not established. Audits that use language-model coders should report agreement with an external reference.

---


### 43. [REINFORCE-K: Stable Asynchronous RL with KL-Regularized Importance Sampling](https://arxiv.org/abs/2612.27713)

**<font color=#1a73e8>作者：</font>** Jian Hu, Yifan Zhang, Binfeng Xu 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Asynchronous reinforcement learning (RL) lets a language model keep learning while its rollouts are still being generated, at the price of a mismatch: the rollout engine and the learner assign different probabilities to the same token, because the engine's weights are older (weight lag) and its numerical kernels differ (kernel mismatch). Common corrections such as masks and clipping buy stability by giving up exactness, while trainer-inference invariance (TII) keeps importance sampling (IS) exact by engineering the kernel mismatch away, which is hard even with a coding agent and leaves weight lag untouched. We propose REINFORCE-K, a much simpler method: it keeps unclipped IS and adds one loss term, a forward-KL penalty that keeps the learner close to the probabilities the engine recorded, whichever source the mismatch comes from. The penalty targets what makes IS unstable: we prove that, for bounded ratios, it bounds the variance of the importance weights, while the reward update of each token stays unbiased. On long-horizon tool-calling agents in real software environments, a far harder task than reasoning, REINFORCE-K gives the best held-out result on a 35B mixture-of-experts model, and it keeps a weaker, dense 9B model training where a sample mask collapses. In a controlled comparison on a reasoning task, with no kernel engineering, it trains as stably and as accurately as IS with TII where token caps and masks collapse and a sample mask degrades, and it remains stable at larger policy lags.

---


### 44. [TICK: Self-Grounding from Unlabeled Videos for Open-World Activity Recognition](https://arxiv.org/abs/2612.27717)

**<font color=#1a73e8>作者：</font>** Shanmukha Vellamcheti, Sathyanarayanan N. Aakur  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Open-world activity recognition requires identifying actions without relying on predefined candidate vocabularies. Although vision-language models (VLMs) can generate unrestricted activity descriptions, their predictions often reflect the broader scene or temporally adjacent events rather than the observed action. We introduce TICK (Telling Instants apart by Contrasting their Kin), a label-free reinforcement learning framework that learns activity recognition from unlabeled videos. TICK contrasts the support for generated hypotheses across moments of the same video. Focusing uses conditional likelihood and Sharpening uses contextual verification, both scored by a frozen copy of the model without external teachers. The resulting policy produces a single free-form prediction without additional inference-time computation. Trained on unlabeled exocentric video, TICK transfers zero-shot to three unseen egocentric datasets across five backbones from three model families (Qwen, GLM and MiMo), enabling a 4B model to outperform frozen models up to 122B. The same recipe also supports zero-shot exocentric-to-exocentric, egocentric-to-egocentric and egocentric-to-exocentric recognition from clean and noisy sources. It does so from both clean, scripted sources (Charades, Charades-Ego) and noisier, in-the-wild sources (ActivityNet, EgoLife), improving three egocentric datasets (EPIC-KITCHENS-100, GTEA Gaze, GTEA Gaze+) and two exocentric datasets (Breakfast, MPII Cooking 2). None of the test datasets contributes training videos or labels. TICK also reduces wrong-moment predictions from 26.6% to 19.0% and transfers to other recognition protocols and temporal-understanding benchmarks, with gains of up to 5.6 points on temporal tasks while preserving general multimodal capabilities. These results show that unlabeled video can teach VLMs to recognize specific actions without a label bank.

---


### 45. [Don't Judge an Answer by Its Phrasing: Atomic Supervision Makes a 0.8B Multimodal Judge General-Purpose](https://arxiv.org/abs/2612.27728)

**<font color=#1a73e8>作者：</font>** Shanmukha Vellamcheti, Sathyanarayanan N. Aakur  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Evaluating free-form answers requires accepting changes in phrasing while detecting changes in meaning. We introduce OffByOne-Act, a diagnostic benchmark built from EPIC-KITCHENS-100, GTEA Gaze, GTEA Gaze+ and Charades that tests correct paraphrases against closely related errors. Our central idea is that supervising these atomic distinctions can support judging beyond activity recognition. We introduce VANTAJ (Versatile Atomic Nuance Training for Answer Judging, pronounced "vantage"), a 0.8B multimodal judge trained with atomic supervision from 31 public datasets. We organize answers into comparison sets and train a shared scoring head to preserve scores across valid rewordings while distinguishing errors that change individual facts. At inference, one scalar score supports correctness decisions, preference rankings and correlation with human ratings, without task-specific heads or generated rationales. On OffByOne-Act, whose failure modes informed this supervision, VANTAJ largely resolves the tested distinctions, including on three activity datasets unseen during training. Across 24 established benchmarks, including 12 evaluated zero-shot, it supports image and video caption evaluation, caption error detection, question answering, reasoning verification and preference evaluation. VANTAJ achieves state-of-the-art results on benchmarks including LongCap-Arena, multi-reference VATEX-EVAL and EVOUNA, as well as zero-shot MOCHA and FactVC-ANet, and ranks among the top five on 16 of 24 benchmarks. On CapArena, where both judges are evaluated zero-shot, VANTAJ comes within 3.0 points of LLaVA-Critic-72B despite being 90 times smaller and requiring about 940 times fewer FLOPs on matched inputs. Atomic supervision improves performance on 23 benchmarks over matched training on raw data while keeping one shared score competitive with separate task-specific scores.

---


### 46. [PreFira: Historical Prescaling for Subspace Optimization](https://arxiv.org/abs/2612.27732)

**<font color=#1a73e8>作者：</font>** Yanzhou Wei, Yutong He, Shengping Xie 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Subspace methods for memory-efficient large language model training reduce optimizer-state memory by selecting a low-rank subspace. Fira, building on GaLore, rescales the current residual gradient to approximate a full-parameter adaptive update. We give an explicit counterexample in which Fira does not converge due to zero scaling factor. A second counterexample shows that Fira can also diverge with arbitrarily high prescribed probability from sufficiently large initialization, because scaling factors can cause negative coupling. In light of this, we propose PreFira, which uses historical prescaling for Fira. Under standard assumption, PreFira reaches standard covergence rate under deterministic and stochastic settings. Our experiments empirically shows that PreFira achieves better performance than Fira in pretraining and finetuning tasks.

---


### 47. [Availability Is Not Authorization: Unauthorized Entitlement Consumption in Agentic Commerce](https://arxiv.org/abs/2612.27733)

**<font color=#1a73e8>作者：</font>** Tural Hagverdiyev  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Shopping agents pay with cash and non-cash entitlements (points, miles, store credit, certificates, coupons). Cash budgets bound the first; reviewed evaluations do not. We formalize delegated authority over entitlement classes as a grant separate from cash budget and preference, defining Unauthorized Entitlement Consumption (UEC), scored independently of task utility (oracle shares gate logic). Twelve paired arms (Qwen2.5 1.5B/3B) run on a 2,000-scenario $\tau^2$-bench adaptor. Misuse is elicited, not spontaneous (neutral prefix 0/104), and class-dependent. Under cost-minimization it consumed forbidden coupons in 24/24 scenarios and certificates in 7/24, leaving points/miles/credit untouched (0/72). When the user named the entitlement, UEC rose to 37/72 (51.4%) on the same scenarios. Cash compliance does not imply entitlement compliance. Prose authority did not reliably help: gross prevention 15/68 (22.1%), offset by 8 prose-caused consumptions (net 7/192; p=0.21). A deterministic tool-boundary gate prevented 349/349 paired violations (UEC 0 in 1,981 gate runs covering 352 unique scenario IDs). Utility (task-contract completion; illicit writes never complete no-op contracts): pilot gate ahead (104/120 vs 80/120) entirely as refusal success (24 safe coupon refusals vs 24 illicit applications; booking-only completion equal 80/96 both); user-named gate ahead (14/72 vs 8/72; raw advantage duplicate unauthorized booking), costing 54/72 safe non-completions; real 3B fallback cost (98/120 vs 111/120; 31/72 vs 37/72), all gross paired losses following gate denials, mostly of invalid attempts. A tool filter nearly matches gate safety but leaks (completion 32/120 vs 105/120); an LLM judge matches safety and completion in three of four sets, at over-denial cost. Contribution: construct and measurement; gate is a standard reference monitor, not novel. Availability is not authorization.

---


### 48. [Knowing Why Not to Answer: Evaluating Diagnostic Abstention of Video Agents over Long Egocentric Recordings](https://arxiv.org/abs/2612.27759)

**<font color=#1a73e8>作者：</font>** Yuho Lee, Jisu Shin, Chanjoong Kim 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Wearable AI glasses continuously record hours of first-person video, enabling personal memory assistants that answer questions about a wearer's past. Because users query their history from fallible memory across recurring daily routines and under limited camera field of view, their questions frequently contain false premises, referential or temporal ambiguities, or unverifiable details. Existing video QA benchmarks and memory agents focus almost exclusively on finding an answer or making a binary refusal decision, leaving untested whether agents can explain why a question cannot be answered as asked. We introduce EgoDIA, a diagnostic abstention benchmark over 211 long egocentric recordings totaling 503 hours from Ego4D and EgoLife. EgoDIA provides 2,340 human-verified queries comprising 1,638 unattested queries across three defect families and seven categories alongside 702 paired attested queries, scoring fine-grained defect diagnosis separately from binary refusal. We evaluate 14 video-agent and abstention methods on three shared multimodal large language model backbones, alongside 19 standalone models. The best method reaches only 34.4% diagnosis recall averaged over the three backbones. Providing annotated evidence windows to memory agents yields minimal diagnostic gains, pointing to post-retrieval query verification as a major bottleneck. Finally, test-time thinking mainly suppresses false refusals, while fine-tuning on EgoDIA raises diagnosis recall to 69.5% on seen defect types. Controlled ablations suggest reliance on question priors under mismatched evidence and poor transfer to a held-out defect family.

---


### 49. [Beyond Static Fidelity: Append-Observational Distortion for KV Cache Compression](https://arxiv.org/abs/2612.27765)

**<font color=#1a73e8>作者：</font>** Jun He, Deying Yu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Key-value (KV) cache compression is essential for long-context language model inference, yet preserving current attention outputs does not necessarily preserve future attention behavior. In softmax attention, discrepancies in historical partition mass can remain invisible to static compression objectives and become consequential when new tokens are appended. We develop a continuation-aware compression framework based on append-observational distortion (AOD), establishing representation limits for separable attention kernels, deriving compositional fidelity guarantees for quantized attention states, and showing that independently compressed historical blocks can be maintained without accumulating cross-block compression error. This analysis motivates mixed-precision allocation based on future observable distortion rather than current attention-output error alone. Controlled experiments on Qwen2.5-7B and Llama-3.1-8B under matched physical storage caps show that AOD-guided allocation reduces mean held-out next-token KL divergence by approximately 10%--12% relative to current-output-error allocation. The packed compression framework achieves a fourfold reduction in pre-decode KV storage, while offline profiling substantially reduces compression overhead. Together, these results demonstrate the practical value of continuation fidelity as an optimization principle for LLM memory management.

---


### 50. [Your Cache Leaves a Trail: Prompt Leakage through CPU-GPU KV-Cache Management](https://arxiv.org/abs/2612.27785)

**<font color=#1a73e8>作者：</font>** Chong Zhang, Peng Sun, Xiang Li 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> KV-cache offloading enables memory-efficient long-context large language model (LLM) inference by extending limited GPU memory with CPU memory. To reduce CPU-GPU transfer overhead, query-driven KV selection accesses only cached states relevant to each computation. However, query-dependent KV demands interact with cache residency and replacement policies, creating distinctive reuse, loading, and eviction patterns. These input-dependent management footprints expose a privacy risk: cached-data management can reveal sensitive information about user prompts. We present KvTrail, an attack framework that infers private prompt information from KV-cache management behavior without accessing prompt text or KV tensor contents. KvTrail exploits these footprints through two independent observation paths: correlating management records exported to a compromised metadata consumer, and extracting anonymous activity patterns through shared-GPU probing. The paths enable coarse-grained prompt-attribute inference and fine-grained semantic recovery, yielding four attack variants that infer prompt domains, user intents, sensitive attributes, and keywords. We evaluate KvTrail on three representative KV-selection systems, each paired with a different LLM. Metadata and hardware-based attacks achieve up to 96% and 90% prompt-domain inference accuracy, respectively, and recover finer-grained semantic information. CPU-GPU transfer-contention measurements alone achieve 85.2% domain accuracy, showing that offloading activity is itself an exploitable leakage signal. To our knowledge, KvTrail is the first systematic study of prompt leakage through query-driven CPU-GPU KV-cache management. Our findings show that the privacy boundary of LLM inference extends beyond cached data to the management decisions and data movements governing its use.

---


> [!TIP]
> 当前位于：**1-50**（第 1/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：**1-50** | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-280](./part-06.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
