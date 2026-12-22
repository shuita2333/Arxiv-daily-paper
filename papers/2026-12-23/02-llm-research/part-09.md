# 🧠 大模型相关研究 | 2026年12月23日

> 本类共 **578** 篇论文：已确认 **530** 篇，待复核 **48** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**401-450**（第 9/12 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | **401-450** | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-578](./part-12.md)

---

### 401. [Enhancing Circuit Diagram Understanding via Near Sight Correction Using VLMs](https://arxiv.org/abs/2612.34335)

**<font color=#1a73e8>作者：</font>** Shreyas Kulkarni, Vivek Kumar, Remish Leonard Minz 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Automated circuit diagram understanding is essential for circuit digitization, circuit design verification, education, etc. Despite its practical importance, current methods struggle with interpreting circuit diagrams reliably. Recent advancements in Vision-Language Models (VLMs) have enabled significant progress in tasks such as Visual Question Answering (VQA), but VLMs still fail to capture basic visual relationships, such as line or circle intersections, that are essential in circuit schematics. In this work, We evaluate state-of-the-art VLMs for circuit diagram understanding and confirm that it face challenges in accurately identifying circuit connections. We propose Near Sight Correction (NSC), a pipeline to transform the circuit diagram into a more meaningful and enhanced circuit diagram by utilizing key elements. This pipeline automatically labels the connection key points in the original diagram. Thereafter we ingest it in a VLM for circuit understanding, either directly through graph generation or through additional VQA tasks. We evaluate our approach in three settings, (i) VQA on circuit components, (ii) VQA on circuit connections, and (iii) directly through graph generation. We name the three settings as Circuit VQA, Connection VQA and Connection Matrix Prediction task, respectively. All three settings are evaluated on adaptations of circuitvqa dataset [14]. Circuit VQA task achieves an accuracy of 87.38%. Connection VQA task and Connection Matrix Prediction task achieves the best F1 scores of 0.723 and 0.8735 respectively.

---


### 402. [Bilge or Qwen? How Response Formats and Decision Thresholds Shape Rating Predictions from Turkish Reviews](https://arxiv.org/abs/2612.34340)

**<font color=#1a73e8>作者：</font>** Ismail Burak Yavru  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> A model can rank high-rated reviews above low-rated ones yet predict nearly every rating as low. We examined this discrepancy in Bilge-9B-base and Qwen3-8B-Base using 7,200 Turkish movie, product and hotel reviews in matched pairs and 2,400 additional movie and product reviews. We compared two ways of combining prompts. One varied the class assigned to each letter and the other varied the order of the options. Each fixed decision used four queries. In a prespecified comparison on the additional reviews, varying the assignment improved balanced accuracy by 26.72 percentage points more for Bilge than for Qwen on movies (97.5% interval 24.68-28.71) and by 22.00 points more on products (19.44-24.47). Qwen retained higher balanced accuracy under both strategies. In exploratory analyses at a zero threshold, averaging log probability ratios for Turkish words shifted the accuracy gap toward Bilge across nine prompt pairs per domain. Bilge led in 11 of the 18 comparisons. Exchanging which task wording preceded the review changed the winner in both domains. With the original prompts on products, a cutoff from earlier reviews raised Qwen's word-based balanced accuracy from 55.98% to 90.51% without changing its ranking of reviews. These results show why evaluations should report how the scores order reviews, how the cutoff assigns classes and which prompt decisions the reported accuracy averages.

---


### 403. [DroidForge: An Agentic Framework to Generate GUI Interaction Trajectories for Task Automation](https://arxiv.org/abs/2612.34342)

**<font color=#1a73e8>作者：</font>** Ngoc-Khai Hoang, Ngoc-Quan Pham, Pham Khanh Chi 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> GUI agents powered by vision-language models offer a promising approach to automating tasks through graphical interfaces. Training these agents requires interaction trajectories, collected through either distillation or discovery. Yet before any trajectory can be generated, a task must be authored to define its objective. We introduce DroidForge, a source-code-informed agentic pipeline that automatically generates executable GUI tasks with valid initial states, golden states, and programmatic completion checks. DroidForge refines each task through iterative validation and repair, without relying on existing task templates or search. Using its own cloud-based agentic system, DroidForge then executes the generated tasks and collects successful interaction trajectories, producing DroidCorpus, which contains over 2,400 tasks across 116 open-source Android applications. Training on DroidCorpus improves all evaluated small Qwen3-VL and Qwen3.5 backbones, achieving state-of-the-art performance on AndroidWorld (87.1%) and reaching 44.8% success on MobileWorld under GUI-only evaluation.

---


### 404. [ImmuneCoT: Learning Reasoning Immunity via Privileged On-Policy Self-Distillation](https://arxiv.org/abs/2612.34353)

**<font color=#1a73e8>作者：</font>** Ziyan Zhang, Fengnian Yu, Jinxv Chen 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Chain-of-thought (CoT) reasoning helps large language models (LLMs) solve complex problems, yet unsafe intermediate steps can steer subsequent reasoning toward harmful assistance. We introduce ImmuneCoT, an immune-inspired on-policy self-distillation (OPSD) framework that trains recovery through controlled exposure to corrupted reasoning prefixes. A frozen teacher initialized from the same base model provides two complementary supervision signals: Recognition conditions on the infected prefix to elicit drift-aware correction, whereas Response bypasses that prefix and anchors behavior to the original request. A Base-adjusted product of experts fuses these signals into token-level targets for the student's on-policy continuations, enabling recovery without privileged triggers at inference. Auxiliary benign examples provide self-tolerance training to limit indiscriminate refusal. We evaluate Qwen3-1.7B, Qwen3-4B, and DeepSeek-R1-Distill-Llama-8B on standard safety, over-refusal, and general-capability benchmarks, and assess Qwen3-4B under H-CoT mid-reasoning hijacking. Under H-CoT, ImmuneCoT achieves a safe recovery rate of 55.5% among cases that were safe before injection. On the subset where both ImmuneCoT and STAR-1 were initially safe, ImmuneCoT leads by 26.1 percentage points. On Qwen3-4B, ImmuneCoT also reduces HarmBench attack success from 30.9% to 6.2%, keeps over-refusal below 4% on both benign benchmarks, and limits the maximum observed capability decrease to 0.4 percentage points relative to Base. On the 8B model, MATH and HumanEval scores improve, while IFEval falls by 5.9 percentage points. These findings support learning recovery from corrupted reasoning states and highlight model-specific trade-offs in general capability.

---


### 405. [Selective Privileged Alignment for Faithful UI Generation](https://arxiv.org/abs/2612.34361)

**<font color=#1a73e8>作者：</font>** Xingyun Hong, Bing Xu, Zhipeng Xu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> UI generation enables models to organize information into interfaces tailored to user requests. However, a renderable interface can still violate a request through errors in entity selection, ordering, computation, or binding facts to the right components. We introduce \methodname{} (Selective Privileged Alignment for User Interface Generation), which combines verifiable outcome rewards with selective privileged distillation to improve request fulfillment without prescribing fixed layouts. Token-level supervision from a frozen teacher with access to training-only semantic answers is weighted by teacher confidence and privileged gain. To evaluate this capability across layouts, we introduce \benchmarkname{}, comprising 480 tasks with real tool results as input contexts. Each task is paired with a layout-independent semantic answer, and format-specific checks distinguish representation validity from task correctness. \methodname{} raises the Strict accuracy of Qwen3-14B from 12.3\% to 39.8\% on A2UI and from 15.2\% to 40.8\% on HTML without collapsing to a small set of interface structures. Ablations support selective supervision, and token-level analysis shows that high-gain positions are enriched in semantic content and bindings. Code and data are available at this https URL

---


### 406. [The Ruler and the Judge: Benchmark-Conditional Evaluation of LLM-as-a-Judge](https://arxiv.org/abs/2612.34382)

**<font color=#1a73e8>作者：</font>** Adrián Ghajari, Alejandro Benito-Santos, V\'ıctor Fresno  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> LLM judges are increasingly used to rank systems and validate claimed improvements, but their validation often reduces to a single question: how well do judge scores correlate with aggregated human ratings? We argue that this question is too fragile. A judge can correlate with human averages while collapsing the rating scale, compressing meaningful margins, or confidently separating systems that humans do not distinguish. Furthermore, a correlation-based workflow always returns a leaderboard, even when the human benchmark cannot support one. We propose a benchmark-conditional measurement framework for LLM-judge validation. Stage 1 audits the human benchmark as a reference ruler using a many-facet ordered Rasch-style model, estimating rater/item fit, conditional precision, and supported pairwise resolution. Stage 2 calibrates each judge as a linked measurement instrument with judge-specific ordinal thresholds. Stage 3 evaluates out-of-sample system-level fidelity using normalized signed-margin fidelity, false-separation diagnostics, empirical transfer intervals, and distributional EMD. On SummEval, HiTZ-BASSE, and HANNA, the framework yields four outcomes: selection, warning, refusal, and abstention, depending on the ruler and judge pool. Calibrated predictions improve observable human-score distribution EMD in 111/135 judge--dimension cases, while the remaining failures are concentrated in the regions flagged by the ruler or judge-instrument audits. Together, these results instantiate benchmark-conditional LLM-judge validation as a protocol for deciding when judge-based claims are warranted, uncertain, or unsupported, addressing a central blind spot of correlation-based judge evaluation.

---


### 407. [Blind at Gigapixel Scale: Visual Information Utilization in MLLMs for Whole-Slide Images](https://arxiv.org/abs/2612.34391)

**<font color=#1a73e8>作者：</font>** Zongyi Chen, Linke Jiang, Rui Chen 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Pathology multimodal large language models (PMLLMs) have attracted increasing attention for their ability to process whole-slide images (WSIs) and support tasks such as diagnosis assistance, question answering, and report generation. Despite strong performance on existing benchmarks, whether these models effectively utilize slide-specific visual evidence remains unclear. Unlike normal images, WSIs require highly compressed visual representations due to their gigapixel scale, raising questions about whether diagnostically relevant information can be accessed and incorporated into model decisions. We systematically analyze visual evidence utilization in PMLLMs by examining their inputs, representations, and predictions. We evaluate representative models across different input paradigms under controlled visual interventions and introduce VAPath, a WSI--QA--ROI benchmark with pathologist-annotated visual anchors for assessing whether model-derived visual signals align with pathology-relevant regions. Our analysis reveals a gap between visual information availability and decision-level utilization: visual interventions often have limited effects on model predictions, while an independent pathology retrieval procedure identifies stronger ROI-associated patterns in WSI patch features than model-derived signals. We further show that multimodal instruction tuning can improve answer fitting without increasing the measured marginal contribution of WSI visual information under our evaluation protocol. These findings demonstrate that benchmark accuracy alone provides an incomplete measure of WSI understanding and motivate evaluations that directly characterize how visual evidence contributes to PMLLM decisions.

---


### 408. [Benchmarking Multimodal-Language Models for Autonomous Driving in Real-World Conditions](https://arxiv.org/abs/2612.34399)

**<font color=#1a73e8>作者：</font>** Daniel Feijoo, Paula Garrido-Mellado, Marcelo Sanchez 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Cameras are a primary perception source in autonomous driving (AD), yet their physical limitations can produce degraded images that compromise the robustness of downstream decision-making and planning. This paper studies the robustness of Vision-Language Models (VLMs) to realistic camera degradations in AD. To this end, we propose a novel data collection methodology based on a synchronized double-rig camera system that records the same scene simultaneously with a clean and a degraded camera, the latter subject to controlled vibration and exposure changes. With this system, we gather 4481 pairs of clean and degraded driving clips, labelled by large-capacity VLMs through a pipeline aligned with human annotation, which constitute our \textbf{MEIGA} dataset, covering 10 driving tasks ranging from object existence to hazard detection. Using MEIGA, we benchmark 16 VLMs, from small models to large-capacity ones, and show that all of them degrade on corrupted inputs. Finally, we show that small VLMs finetuned on MEIGA match or surpass large VLMs, and that training on a mixture of clean, synthetic and real degraded data yields the best results on degraded clips. Code and dataset at this https URL.

---


### 409. [TABS: A Dual-Track Training Algorithm Benchmark Suite across Classical and Foundation Models](https://arxiv.org/abs/2612.34407)

**<font color=#1a73e8>作者：</font>** Da Chang, Cheng Chen, Chunhao Han 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> The choice of optimizer directly governs the convergence rate, compute cost, and final quality of deep neural networks, yet existing training benchmarks focus largely on small- to medium-scale GPU workloads. We introduce TABS (Training Algorithm Benchmark Suite), an open-source, 11-task dual-track benchmark spanning the Classical Model Track (ResNet-50, ViT-B/32, WMT18 En-Zh Transformer, Conformer ASR, GCN molecular prediction, and Matbench crystal regression) and the Foundation Model Track (Qwen3 with 1.7B/30B-A3B scaling, Qwen2 MoE 7B-A1.5B, CodeParrot-small, Stable Diffusion v2, and Qwen2-VL-2B alignment). Separating fixed task boundaries from the replaceable optimizer space, TABS combines Time-to-Target and Fixed-Budget evaluation and reports normalized relative time scores separately per track and timing scope.
On Huawei Ascend 910C NPU clusters (1 to 64 NPUs), we benchmark seven optimizer families (AdamW, NAdamW, NAG, SGDM; Muon variants, AdamW, LAMB, SignSGD). First, rankings shift with evaluation criteria: across five pure-training Classical Track tasks, AdamW and NAdamW average 96.94 and 73.52, leading ResNet-50 at Top-1 >= 65.60%, whereas only SGDM and NAG satisfy Top-1 >= 76% and Top-5 >= 93% within 90 epochs (77.193% vs. 74.906% final Top-1). Second, step efficiency trades off against step latency: across two Foundation Track target tasks, the Muon family averages 96.32 vs. 82.29 for AdamW; on Qwen2 MoE, Muon reaches loss <= 2.90 in fewer steps (2,500 vs. 3,000) but takes longer in wall time due to 29.3% higher step cost (13,743 vs. 12,731 s), while on Stable Diffusion v2, saving 2,000 steps cuts wall time by 35.4% (6,231 vs. 9,649 s). Third, WMT18 sweeps, 3,200 Matbench runs (1.28% divergence), and Qwen2-VL-2B paired seeds quantify sensitivity and multi-seed variance.

---


### 410. [Mix Merge: Improving LLM Pre-Training by Merging Across Data Mixtures](https://arxiv.org/abs/2612.34421)

**<font color=#1a73e8>作者：</font>** Bing Liu, Zihang Zeng, Zhehao Huang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In large language model (LLM) pre-training, model merging offers a horizon-free alternative to learning-rate decay without fixing the training length in advance, with most existing studies focusing on merging checkpoints trained on the same dataset. In practice, however, large-scale pre-training often trains multiple late-stage runs from a shared checkpoint with slightly different data mixtures, and typically only the best-performing run is selected while the remaining ones are discarded. In this paper, we show that these runs need not be discarded: merging checkpoints across nearby data mixtures gives a stronger base model. We call this method Mix Merge, a simple weight-averaging strategy that combines periodic checkpoints across runs with no extra training cost. On Ling-3.0-flash, a 124B Mixture-of-Experts (MoE) model, this approach beats single-run averaging even under the same total training tokens and improves further when combining complete runs; comparison with Ling-3.0-tiny (7.9B MoE) shows that these gains are much stronger at larger scale. Finally, we give a theoretical explanation of this gain from a local convex-optimization perspective.

---


### 411. [RoboColon: Evidence-Grounded Multi-Agent Collaboration for Trustworthy Polyp Diagnosis](https://arxiv.org/abs/2612.34423)

**<font color=#1a73e8>作者：</font>** Jiawei Gao, Jie Xu, Qin Wang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Lacking explicit evidence constraints, the reasoning processes of vision-language models often yield plausible yet inaccurate diagnoses. Multi-agent debate frameworks, which has recently emerged, attempt to mitigate this bias by introducing diverse perspectives through free-form discussions. However, such free-form discussions lack explicit evidence constraints, resulting unsupported reasoning,and textual noise spread during the interaction. To address these issues, we propose RoboColon, a diagnostic pipeline that employs multi-agent debate with iterative correction to achieve concise, evidence-based polyp image diagnosis. First, to lay a foundation for the diagnosis, we design a novel evidence extraction process, where we invoke task-specific evidence models for lesion localization, guideline retrieval and segmentation. Second, we propose PolypDebate, a staged claim-level debate paradigm, where agents independently formulate diagnoses, cross-review one another's claims, and revise those less reliable claims, ultimately to generate the final diagnosis. This staged process restricts the discussion scope to suppress textual noise while grounding diagnostic claims in visual and clinical guideline evidence. Finally, we propose PolypTrust, a matrix that enhances diagnostic accuracy by evaluating multi-agents'responses through confidence scoring and selecting the most reliable answer to construct the final diagnosis. Experiments demonstrate that RoboColon outperforms single-agent and multi-agent baselines by an average of 5%, achieving an average LLM-Score of 88.09 for report-level quality, a Colon-DLC score of 82.50 for attribute-level correctness, and a Textual-NSR of 0.83 for the noise ratio. These results demonstrate that RoboColon enables more evidence-grounded and concise polyp diagnosis, suppressing unsupported diagnostic content.

---


### 412. [Reinforcing Memory-Based Search Agents via Retained-State Credit Assignment](https://arxiv.org/abs/2612.34425)

**<font color=#1a73e8>作者：</font>** Yifan Song, Zhicheng Yang, Yihong Luo 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Memory-based search agents compress interaction histories into compact memories, limiting context growth during multi-turn search. However, useful evidence can be omitted or distorted during memory updates, so successful retrieval alone does not ensure that later turns can use it. Outcome-level supervision does not explicitly distinguish the contributions of individual search-memory conversations to the retained state. To address this gap, we introduce Messi, a reinforcement learning framework that couples retained-state reward design with conversation-level credit assignment. Specifically, Messi defines a memory-state reward based on changes in answerability across consecutive memories, using gold-answer likelihood under a frozen reader to evaluate what remains useful after compression rather than what is merely retrieved. For credit assignment, Messi incorporates the resulting feedback into the search and memory conversations, encouraging the reasoning, querying, and memory-writing actions to jointly produce more useful retained states. The framework preserves outcome-level supervision, requires only final-answer annotations, and introduces no additional inference-time scoring module. On seven question-answering benchmarks, Messi achieves 45.41% and 48.89% average exact match with Qwen2.5-3B and Qwen2.5-7B, respectively. The rate of positive-gain memory updates rises by 10.9% relative to this http URL code is available at this https URL

---


### 413. [Detecting Contextual Hallucinations by Pooling and Probing Attention-Head Outputs](https://arxiv.org/abs/2612.34434)

**<font color=#1a73e8>作者：</font>** Steffen Castle, Maximilian Dustin Nasert, Christopher Ebert 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Retrieval-augmented language models can produce claims that are unsupported by their supplied context, motivating methods for detecting contextual hallucinations. Prior work has shown that truthfulness and hallucination can be predicted from internal model representations, suggesting that these failures leave detectable signatures within the model. Building on linear probing methods for truthfulness, we pool each attention head's current-value contributions across generated positions into a response-level representation and train a linear probe to learn a hallucination-discriminating axis. Across multiple RAG hallucination benchmarks and model families, HeadAxis consistently matches or exceeds strong white-box hallucination detectors. Analysis shows that the axes capture a hallucination signal that generalizes across datasets and can be decomposed across response tokens without additional supervision, while ablations show that the representation is robust across alternative design choices.

---


### 414. [Automated Clinical Summary Generation from interRAI Assessments Using Large Language Models: A Multi-Method Evaluation of Quality, Safety, and Equity](https://arxiv.org/abs/2612.34436)

**<font color=#1a73e8>作者：</font>** Mahfuz Rahman, Devindi Madubhashini Dissanayake Adikaramge, Vajisha Wanniarachchi 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> interRAI assessments are mandated for all publicly funded home and residential aged care in New Zealand. Each includes hundreds of item responses and algorithm-generated scores, a complex record that is difficult for non-specialists to interpret and challenging for large language models (LLMs). We examined whether enriching interRAI data into human-readable text with a purpose-built Codebook improves the quality and safety of LLM-generated summaries, whether retrieval-augmented generation (RAG) adds further benefit, and whether summaries differ by patient ethnicity. Using GPT-4.1, we generated 560 summaries across Home Care (HC) and Long-Term Care Facility (LTCF) settings, three data preparation approaches (raw, Codebook-enriched, and enriched with RAG), and two audiences (clinicians and care staff), for 80 patients in the main evaluation (equal Māori and European representation) and 40 for bias analysis. Evaluation combined automated error analysis, a modified PDQI-9 instrument, semantic similarity, and expert clinical review. Enrichment improved mean quality scores by about 9% (to 3.82 of 5 for HC and 3.92 for LTCF; Cohen's d = 0.692 and 0.708; P < 0.0001) and reduced major hallucinations by 35-39%. RAG gave no consistent additional benefit, slightly reducing major hallucinations in HC but increasing them in LTCF. Care staff summaries scored higher than clinician summaries in both settings. Expert review identified assumption-making in RAG summaries that automated metrics did not detect. No systematic ethnic bias was detected between Māori and European patients. Codebook-based enrichment can improve LLM summarisation of structured clinical assessments and offers a template for other structured health data. While RAG shows promise for complex cases, its tendency to fill gaps with plausible but unverified assumptions warrants careful human evaluation before clinical deployment.

---


### 415. [SelfSCRIBE: Self-Distillation Policy Optimization from Verified Teacher Rollouts](https://arxiv.org/abs/2612.34439)

**<font color=#1a73e8>作者：</font>** Nadav Benedek, Tal Fialkow, Eli David  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Self-Distillation Policy Optimization (SDPO) turns the textual feedback on a model's own attempt into a dense training signal: the same model, conditioned on the feedback, acts as a teacher whose next-token predictions are distilled into the unconditioned student. We discover a limitation: the privileged context induces an unwanted answer style in the teacher, the student copies that style and carries it to unrelated tasks, and this bad-style drift contributes to the forgetting under SDPO. Moreover, we find that letting the teacher write the response gives better guidance and makes the teacher's samples verifiable, a check that SDPO cannot make since its teacher never writes. We propose SelfSCRIBE, in which the teacher writes, each teacher sample is verified, and the student is distilled along the teacher's tokens. A hardness-adaptive rollout allocation that favours the unsolved questions curbs the drift, and the result is better learning with less forgetting. On LiveCodeBench v6, SelfSCRIBE reaches 55.0 against 51.5 for SDPO with Qwen3-8B and 41.5 against 35.4 with Qwen3-1.7B, while SDPO loses 10 IFEval points at 8B and SelfSCRIBE loses almost none. We release the code of the presented method.

---


### 416. [Where Should Agent Experience Live? Exclusive Channel Allocation for LLM Agent Co-Optimization](https://arxiv.org/abs/2612.34481)

**<font color=#1a73e8>作者：</font>** Shaohua Hu, Yaohui Jin, Hao He  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> LLM agents store execution experience from trajectories in two media: model parameters and an external harness. Existing co-optimization methods update the two media according to a fixed topology, without considering that the same trajectory update can have different effects in different media. We find that using the same batch of trajectories to update different media induces different agent behaviors, which motivates the medium-allocation problem: which medium should carry the experience borne by a batch of trajectories. We propose \emph{Exclusive Channel Allocation} (ECA), which compares the two agents that update different media from the same batch of trajectories at each step and allocates each batch to the better one. On AutomationBench and AppWorld, ECA outperforms the strongest baseline by 4.5 and 3.1 points, respectively, supporting the necessity of the allocation problem and the effectiveness of our scheme.

---


### 417. [Task Identity Lives in a Subspace: Parameter-Free Routing and Geometry-Managed Expert Allocation for Continual Learning of Language Models](https://arxiv.org/abs/2612.34486)

**<font color=#1a73e8>作者：</font>** Yazan Alshoibi, Naeemullah Khan  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Continual learning with a frozen language model keeps one small adapter, or expert, per task, but at test time the model must pick the right expert without being told the task. Existing methods pick it with a trained router, which drifts as new tasks arrive and must itself be protected from forgetting. We show that this choice needs no training. On the hidden states of a frozen model, each task occupies its own low-rank subspace, and that subspace identifies the task far better than the task's mean, within two points of a classifier trained to predict the task. We route each test input to the task whose subspace fits it best, so the router has no trained parameters and a new task never changes how an earlier input scores against the earlier tasks. The same subspaces propose when a new task may share an existing expert, and two cheap checks decide whether it does: the tasks must use the same answers, and the expert must already help. We evaluate on the widely used 15-task benchmark of text classification, covering sentiment, topic, natural language inference, paraphrase, reading comprehension, word sense, and causal reasoning, where the model must generate the answer word. Without being told the task, the router picks the right expert for 98.3% of inputs, and the system reaches 82.3% average accuracy with 0.2 points of forgetting, or the same accuracy with 12 experts instead of 15 when tasks share, above every published result on this benchmark, including one that replays generated data of earlier tasks. These results show that task identity is already present in a frozen model's hidden states, so choosing an expert needs no training.

---


### 418. [Seeing Through Corneal Reflections: Open-Vocabulary Object Recognition from Corneal Imagery](https://arxiv.org/abs/2612.34491)

**<font color=#1a73e8>作者：</font>** Shiqiang Wang, Shilei Huang, Mingxu Zhou 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> The human cornea naturally reflects the surrounding scene, providing an unobtrusive modality for ambient perception. However, corneal reflections are severely degraded by iris texture interference, spherical distortion, motion blur, and optical attenuation, making direct semantic recognition highly unreliable. We propose a unified framework comprising an optics-guided prompt synthesis pipeline, degradation-aware reflection enhancement, and open-vocabulary object recognition. The pipeline injects corneal optical priors into a generative model to construct a paired synthetic dataset of degraded and clear corneal reflections. We then train REDA-Net using scene-guided privileged-context training, in which paired scene images guide the contextual stream only during training, while inference requires only duplicated degraded reflections. A vision-language model then performs zero-shot open-vocabulary recognition on the enhanced reflection. On the controlled synthetic benchmark, our framework increases semantic-match accuracy from 51.50% to 66.17% over direct VLM inference on degraded reflections, while achieving an end-to-end inference latency of 3.53 s on edge devices. To our knowledge, this is the first systematic framework for direct open-vocabulary object recognition from human eye images, providing a technical foundation toward privacy-preserving wearable perception through synthetic training data and on-device inference.

---


### 419. [Exploiting Token-Expert Affinity for Efficient Distributed DLM-MoE Inference](https://arxiv.org/abs/2612.34507)

**<font color=#1a73e8>作者：</font>** Xinhao Sun, Maoliang Li, Huadong Zhang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Diffusion language models (DLMs) have emerged as a promising alternative to auto-regressive models with block-wise parallel decoding. However, as DLMs adopt Mixture-of-Experts (MoE) architectures to scale model capacity, the combination of parallel decoding and token-wise routing causes expert explosion: tokens processed concurrently activate a large fraction of the expert pool, incurring substantial computation and cross-device communication under distributed deployment. Existing methods mostly adopt an expert-centric perspective, which regulates only expert activation, thereby overlooking the underlying token-expert coherence including token-wise routing distribution and expert co-activation patterns, which provides important locality exploitation opportunities. We instead formulate DLM-MoE inference from a joint token-expert perspective, characterizing token-expert affinity that captures both token groups with correlated expert activation and experts repeatedly co-activated by overlapping token groups. Subsequently, we develop an affinity-aware distributed inference framework that coordinates expert placement, token assignment, and runtime adaptation. Experiments on typical benchmarks demonstrate that our method achieves up to $1.36\times$ speedup with little accuracy degradation.

---


### 420. [CoSAE: Teaching Sparse Autoencoders a Trick for Semantic Consistency](https://arxiv.org/abs/2612.34516)

**<font color=#1a73e8>作者：</font>** Eyad Alshami, Ada Görgün, Robin Hesse 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Sparse autoencoders (SAEs) learn sparse decompositions of neural network activations through reconstruction and sparsity objectives, supporting concept discovery, model interpretation, and steering through feature interventions. A common limitation of SAEs is that they can learn different codes for semantically related regions. To account for this problem, we introduce Consistent SAE (CoSAE), which augments patch-level SAE training with a semantic contrastive objective. Using patch affinities from a frozen DINO teacher as a proxy for semantic relatedness, CoSAE encourages similar sparse codes for related patches and dissimilar sparse codes for unrelated patches within each image. Within a Matryoshka SAE, we apply this objective to selected nested prefixes, leaving the final group of concepts without direct semantic supervision to retain capacity for patch-specific variation. We extensively evaluate CoSAE across several datasets and tasks using complementary measures of concept quality, spatial localization, and representation consistency. CoSAE improves both Locality and Locality consistency over the baselines, and substantially increases representation consistency within and across images. The learned concepts enable more successful steering of downstream vision-language models while requiring interventions on fewer concepts than the baselines. More broadly, this work suggests that external semantic signals can be a practical lever for shaping what SAEs learn, beyond reconstruction and sparsity alone.

---


### 421. [Runtime Monitoring of Automated Cyber Response under Action-Dependent Evidence Loss](https://arxiv.org/abs/2612.34521)

**<font color=#1a73e8>作者：</font>** Nikolaos Kekatos, Georgios Koutidis, Mihaela Curca 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> In this paper, we study the admission of automated response actions in security operations centres when the actions themselves remove the evidence that later decisions need. Playbooks and language-model agents select responses at run time, such as blocking addresses and isolating hosts, and each response changes the network and the telemetry that the next decision relies on. Current validators judge each action in isolation, although many safety requirements depend on the combined effect of several actions, for example that a critical server stays reachable from a critical peer. Herein, we consider such sequence-level requirements when the response itself causes the evidence loss. We prove that no validator that sees one action at a time is both sound and complete for them, and that no monitor with two verdicts is both sound and complete for reachability under this loss. We propose a monitor that evaluates the policy at the confirmed and at the dispatched actions, answers UNKNOWN when the two disagree, and is sound under three stated assumptions. We evaluate it on the response path of a real SIEM/XDR platform, on Linux network namespaces, on generated topologies and on public SOAR playbooks. Unlike monitors that count only confirmed or only dispatched actions, it gives no wrong verdict, and it withholds far fewer verdicts on safe actions than a monitor that requires complete evidence.

---


### 422. [PII-RADAR: RApid Detection And Replacement for PII Scrubbing](https://arxiv.org/abs/2612.34527)

**<font color=#1a73e8>作者：</font>** Antoni Kowalczuk, Bartłomiej Marek, Om Thakkar 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Large language models have been shown to leak their training data, which becomes a privacy risk when this data contains personal information. That vulnerable data is commonly removed using scrubbers, i.e., tools that detect personally identifiable information (PII) in a document. However, scrubbers are imperfect and miss some PII in the training data. In this work, we first show that, while scrubbing leaves less information exposed, the PII it misses becomes significantly more vulnerable. The leakage we observe increases with the detection rate, so scrubbers with stronger detectors increase the risk for missed PII. We identify PII removal as the primary cause of this leakage, because it leaves only a small amount of real PII in the dataset, which the model then memorizes. While synthetic rewriting of the detected PII should, in theory, resolve this issue, current rewriting tools generate highly repetitive or malformed text, increasing the risk similarly to removal. To address this issue, we propose PII-RADAR, a novel scrubber that replaces each detected PII with a realistic one of the same type, drawn from a pool of validated synthetic identities and formatted to match the original document. Contrary to other rewriting scrubbers, PII-RADAR's replacements are diverse, well-formed, and non-repetitive, lowering the privacy risk of any PII it misses by up to 3x compared to baselines. Moreover, PII-RADAR outperforms all evaluated scrubbers on five of seven benchmarks, establishing a new state of the art in PII detection, while being up to 10x faster than other scrubbers that replace rather than redact. Our code and data are available at this https URL.

---


### 423. [Detecting Hallucinations on the Fly with Ensembles of Linear Probes](https://arxiv.org/abs/2612.34542)

**<font color=#1a73e8>作者：</font>** Ryuhei Miyazato, Shunsuke Kitada, Satoshi Hara  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Automatically detecting hallucinations in large language models (LLMs) is essential for the reliability and safety of AI. Existing internal-representation-based detectors achieve strong accuracy but often require costly post-generation processing. We propose FLEET, a hallucination detection method that selectively ensembles linear probes trained on diverse internal representations and applies them on the fly during generation. By combining informative probes, FLEET achieves high detection accuracy without relying on large nonlinear classifiers. Crucially, FLEET exploits probe linearity to accumulate scalar scores during generation without storing high-dimensional activations, preserving the predictions of its offline counterpart. Experiments across three benchmarks and three LLMs show that FLEET achieves detection accuracy comparable to that of substantially larger nonlinear detectors. FLEET also enables early prediction of answer-level hallucinations using only a small fraction of each generated answer. Across batch sizes ranging from 1 to 64, FLEET adds less than 1\% generation-time overhead on average, with negligible additional GPU memory usage. These findings demonstrate that accurate hallucination detection can be achieved during LLM generation with negligible computational overhead.

---


### 424. [MedRoAM: Improving Rollout Robustness and Intervention Sensitivity in Medical Language World Models](https://arxiv.org/abs/2612.34548)

**<font color=#1a73e8>作者：</font>** Qihuang Zhong, Hao Guan, Dacheng Tao  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Medical language world models (LWMs) use large language model (LLM) backbones to predict how a patient's state evolves given the clinical history and an intervention. Despite their promise, medical LWMs remain at an early stage of development, and their limitations are not yet well understood. Through a series of preliminary analyses, we identify two key shortcomings: (1) limited rollout robustness, reflected in a substantial performance drop from teacher-forced to autoregressive simulation, and (2) weak intervention sensitivity, where predictions barely change even when the probing intervention is removed. To address these shortcomings, we propose MedRoAM, which jointly optimizes two simple-yet-effective training objectives: Privileged Self-Distillation (PSD) and Intervention Response Alignment (IRA). PSD uses a frozen teacher conditioned on ground-truth histories to guide a student trained on a mixture of clean and noisy rollout histories, encouraging robustness to accumulated errors while anchoring predictions to the initial model. IRA incorporates pharmacological knowledge to align numerical response estimates across the original intervention, its removal, and a similarly acting substitute. Extensive experiments across several LLM backbones show that MedRoAM improves autoregressive rollout accuracy on in-distribution and out-of-distribution data while largely preserving teacher-forced performance. Evaluations on 14 supervised and 7 held-out intervention-response probing pairs further demonstrate improved intervention sensitivity and pharmacological consistency.

---


### 425. [The Relevance Trap: Self-Confirmation Drives Hallucination in Visual Token Pruning](https://arxiv.org/abs/2612.34553)

**<font color=#1a73e8>作者：</font>** Chaehee Song, Seokil Ham, Wonjun Lee 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Visual token pruning reduces the inference cost of multimodal large language models by keeping only a subset of visual tokens, and instruction relevance is widely regarded as an effective criterion for selecting them. We identify a counterintuitive failure mode of this criterion, which we call self-confirmation. Even when the queried object is absent, high-relevance tokens may capture query-aligned cues while broader scene context is discarded, leaving the model with evidence biased toward the queried premise. The model then confirms that premise rather than verifying it, turning grounded negatives into hallucinated positives. Whereas prior work has primarily framed token pruning as a remedy for hallucination, we show that relevance pruning can itself induce hallucination at the evidence-selection stage. This failure intensifies as relevance concentrates on a smaller subset of tokens, yet aggregate metrics can conceal it: at a 64-token budget, relevance-only pruning matches the full-token model's F1 while nearly doubling its false positives. To mitigate self-confirmation, we introduce SHARP, a training-free, concentration-adaptive pruning method that restores complementary context and attenuates dominant query-aligned cues. SHARP reduces false-positive hallucinations without merely shifting errors toward omission. As pruning methods approach full-token aggregate performance, their hallucination-omission balance becomes increasingly important, motivating separate reporting and application-dependent control of both error types. Code is available at this https URL.

---


### 426. [HoltSeer: Exponential Smoothing for Robust Cache-then-Forecast in Highly Accelerated Diffusion Sampling](https://arxiv.org/abs/2612.34558)

**<font color=#1a73e8>作者：</font>** Bukun Huang, Benlei Cui, Zhizeng Ye 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Feature caching offers training-free acceleration for diffusion models by skipping selected network evaluations. Cache-then-reuse methods substitute cached features, whereas cache-then-forecast methods predict their temporal evolution. At high acceleration ratios, computed features become sparse, making forecasts over the intervening timesteps increasingly sensitive to local modeling errors. The challenge is to represent local feature evolution accurately with a lightweight predictor under this limited computation budget. We propose HoltSeer, a training-free cache-then-forecast method that models local diffusion feature evolution through a smoothed level--trend state inspired by Holt's exponential smoothing. The level component summarizes recent cached features, the trend component tracks local directional changes, and a trend-scaling coefficient controls extrapolation. We implement this predictor through a bounded sequence of recursive forecasts with periodic full network evaluations; predicted features enter the same state update as computed features. Experiments on FLUX.1-dev, Qwen-Image, and Wan2.1 show improved reference-based fidelity over the evaluated caching baselines at large cache intervals while retaining competitive latency. Our code is available at this https URL.

---


### 427. [LLScenes: A Dataset of High-Fidelity 3D Scenes Modeled Agentically from Real-World Scans](https://arxiv.org/abs/2612.34577)

**<font color=#1a73e8>作者：</font>** Yuheng Liu, Yuelin Xin, Baihan Yang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We present LLScenes, a collection of editable 3D scenes reconstructed from images of real environments. The models reproduce the captured views and provide a starting point for physical simulation. The first release includes 1,000 outdoor scenes from DL3DV and 1,000 indoor scenes from ScanNet++. For each scene, a coding agent estimates the layout from multiple views and writes Python code to construct the geometry, assign materials, and set up lighting. It then renders the scene from the original camera viewpoints and compares the results with the source images to guide further revisions. We review every scene manually before release. Each Blender project preserves the camera trajectory alongside the geometry, materials, and lighting. Users can edit individual objects, add joints and physical properties, and render the resulting changes from the original viewpoints.

---


### 428. [Plausible but Wrong: A Statistical Evaluation of GPT Models on High-Stakes Migration Statistics](https://arxiv.org/abs/2612.34578)

**<font color=#1a73e8>作者：</font>** Hector M. Ramírez Contreras, Ravinithesh Annapureddy, Daniel Gatica-Perez  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> LLMs increasingly serve as general-purpose information systems, including for factual queries about public statistics. In high-stakes domains such as migration, where data accuracy shapes both policy and public attitudes toward at-risk populations, models may answer queries about social groups unequally. We evaluate this concern empirically using GPT-4 Turbo, GPT-4o, GPT-5 chat, and GPT-5.1 on migration-related education statistics. Each model receives zero-shot queries on educational-attainment distributions for national and foreign citizens aged 25--54 across 34 European countries from 2020--2023. We compare outputs against official Eurostat data using RMSE, total variation distance (TVD), cosine similarity, distributional analysis, and response-coverage rates. Across models, results show a consistent gap between plausibility and accuracy: all models preserve broad distributional structure (cosine similarity > 0.93), while deviating substantially from ground-truth values (RMSE 10--14 and TVD 12--16 percentage points). We characterize this combination of structural plausibility and numerical error as an output-level analog of the illusion of competence. GPT-4 models also produce explicit non-answers for 30--78\% of responses, with refusals (explicit non-answers) up to 3.4 times as frequent for foreigners than for nationals. GPT-5 models eliminate refusals but return hallucinated values. These findings show that pluralistic evaluation must distinguish legitimate human variation from unsupported model variation and assess whether factual information remains comparably available and reliable across social groups.

---


### 429. [Where Medical Responses First Go Wrong: Logic-Threaded Semantic Tree for Hallucination Detection and Correction](https://arxiv.org/abs/2612.34602)

**<font color=#1a73e8>作者：</font>** Haonan Qin, Xiao Song, Ruiying Chen 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Hallucinations in clinical large vision-language model responses arise when claims are unsupported by medical images, patient context, or medical knowledge, and may further cascade toxically when subsequent claims depend on earlier erroneous statements. However, existing methods largely verify clinical claims independently, overlooking both inter-claim dependencies and the multimodal contextual evidence needed to assess each claim. To address these limitations, we propose MedFH, a unified framework for First-Hallucination-aware detection and correction. Specifically, MedFH explicitly models claim dependencies through logic threads over a unified semantic tree, which serves as a structural backbone for query and response sentences and claims. Building on this representation, MedFH subsequently verifies each claim against two complementary sources of evidence: grounding evidence obtained from external tools and predecessor evidence selected through logic threads. Based on the verification results, MedFH locates the first hallucinated claim and uses its direct logical successors as cascade proposals to guide revision from its source sentence onward. We also introduce MedLHallu-Bench, a multimodal benchmark for medical hallucination detection, first hallucination localization, and correction in radiology report generation and diagnostic reasoning. Experiments on MedLHallu-Bench show that MedFH consistently outperforms state-of-the-art baselines, and external evaluation further supports its effectiveness in correcting hallucinations in naturally generated responses. The code and data are available at: this https URL

---


### 430. [Leveraging Diffusion MLLMs for Image Editing via Dynamic Masked Generation](https://arxiv.org/abs/2612.34608)

**<font color=#1a73e8>作者：</font>** Zhen Wang, Yilei Jiang, Fengda Zhang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Diffusion Multimodal Large Language Models (dMLLMs) have recently emerged as a powerful paradigm for multimodal generation. Their localized and progressive masked generation property naturally provides a promising foundation for training-free text-based image editing, \ie, explicitly preserving editing-irrelevant regions from the source image, while treating regions to be edited as masked tokens for regeneration guided by the target prompt. Existing dMLLM-based editing method, however, relies on fixed edit masks, static source guidance, and pre-defined generation trajectories, resulting in inflexible edit localization and degraded source consistency. In this paper, we propose DynEdit, a general training-free framework that better exploits the intrinsic generation properties of dMLLMs for flexible and faithful image editing. Specifically, we introduce a parallel dual-branch framework that enables dynamic masked generation with three key designs: 1) Dynamic edit localization to automatically identify editable tokens throughout generation. 2) Adaptive source guidance to adjust source preservation according to specific editing areas and generation steps. 3) Edit-aware token decoding to dynamically refine the decoding schedule for more reliable generation. Extensive experiments on diverse image benchmarks have demonstrated that DynEdit consistently improves editing quality, editing efficiency, and source preservation under both mask-free and external mask-grounded settings, exhibiting strong generalization in various editing scenarios.

---


### 431. [Turath-Nusantara: A Clean-Room Unicode 16.0 Benchmark and Neuro-Symbolic Toolkit for Kitab Kuning, Pegon, Jawi, and Pesantren Makna Gandul](https://arxiv.org/abs/2612.34617)

**<font color=#1a73e8>作者：</font>** Ridlo Abelian  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Southeast Asian Islamic textual heritage, spanning unvocalized Classical Arabic (Kitab Kuning Gundul), Javanese/Sundanese/Madurese Aksara Pegon, Malay Aksara Jawi, and Pesantren interlinear grammatical glosses (Makna Gandul / rumuz), remains severely underserved by modern large language models (LLMs). Existing benchmarks fragment this ecosystem into disconnected silos: indigenous script benchmarks evaluate OCR and transliteration without Classical Arabic diacritization (Auto-Tashkeel) or Makna Gandul parsing, while Arabic diacritizers silently corrupt Pegon and Jawi codepoints (collapsing Pegon ga U+06AE vs. DBP Jawi U+0762, Pegon nya U+06D1 vs. Jawi U+06BD, or stripping the official Unicode 16.0 Pegon pepet U+0897). We introduce Turath-Nusantara v0.2, a clean-room Apache-2.0 benchmark of 240 balanced items across 4 tracks paired with a zero-dependency deterministic symbolic toolkit (this http URL, 34/34 unit tests, 240/240 oracle self-test PASS) and a Neuro-Symbolic Guarded Auto-Tashkeel pipeline. Evaluating 4-bit open-weight models across NVIDIA L4 (aisingapore/Qwen-SEA-LION-v5-9B, NF4) and Apple M4 (mlx-community/Qwen3-8B-4bit, MLX) on v0.2 (n=240) exposes severe pure-LLM failure modes: zero-shot overall exact accuracy reaches only 23.75% (SEA-LION) and 9.17% (Qwen3), with 5.00% Unicode 16.0 script normalization and base consonant hallucination on 23.3%-31.7% of Auto-Tashkeel items. Integrating our Neuro-Symbolic Guard raises overall exact accuracy to 82.08% (+58.33 pp) and 77.50% (+68.33 pp), enforces 100.00% consonant integrity, and cuts Auto-Tashkeel DER by 21.4% relative overall (0.2215 to 0.1742) and 32.6% relative on Arabic-Pegon/Jawi code-switched lines (0.4222 to 0.2847).

---


### 432. [Hy World 3: Towards High-Resolution, Large-Scale, and Editable 3D Worlds Generation](https://arxiv.org/abs/2612.34622)

**<font color=#1a73e8>作者：</font>** HyWorld Team  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We introduce \textbf{Hy-World 3}, a multimodal world model that systematically advances Hy-World 2 toward high-resolution, large-scale, and editable 3D world generation. Generating such worlds requires connecting visual synthesis, faithful spatial representations, and goal-directed manipulation. Hy-World 3 brings these capabilities together through three complementary modules: generator, reconstructor, and composer. The generator produces panoramas and high-resolution novel views to support the creation and exploration of expansive 3D scenes. The reconstructor produces geometrically accurate and visually faithful 3D representations, providing a spatial foundation for interaction and downstream simulation. The composer uses coding agents to edit and decompose reconstructed scenes and integrate mesh assets, preparing generated environments for downstream simulation and applications. This report presents the core capabilities of Hy-World 3 and showcases applications spanning 3D world generation, interactive exploration, and agent-assisted 3D editing. By connecting visual generation, reconstruction, and agent-driven composition, Hy-World 3 takes a step toward unified world models that enable people and agents to create, explore, and reshape 3D worlds.

---


### 433. [Self-Managing Agent Teams Achieve Collective Intelligence](https://arxiv.org/abs/2612.34628)

**<font color=#1a73e8>作者：</font>** Xinglang Zhang, Hang Li, Donglin Bai 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Teams of language model agents promise Collective Intelligence: achieving together what independent agents cannot at the same cost. For a team, intelligence lies as much in organizing the work as in doing it. Yet most multi-agent systems hand the work to the whole team but leave the organizing to a single mind: a designer who fixes roles, team size, or information flow in advance, or an orchestrator who decides for everyone. In long-horizon tasks, organizing outgrows a single mind just as the work does: the right organization shifts with progress that no designer can foresee and no orchestrator can follow. We introduce Self-Managing Agent Teams (SMAT), in which organizing, like the work itself, belongs to the whole team. Every member holds equal authority to shape the team, deciding when members join, pause, resume, and leave. Every member can also change what the team knows, curating shared context to keep it current. Across ProgramBench, SWE-sweep, and Terminal-Bench 4.1, SMAT surpasses independent runs in aggregate as well as orchestrator-led and fixed-size decentralized teams at no greater cost, beating 32-agent teams by 8.9 points at 43% lower cost on ProgramBench. To test whether agent teams can surpass in hours what human experts build over years, we tasked SMAT with building an SMT solver from scratch: in three hours, it outscored all five SMT-COMP 2026 track winners with up to 147 active agents. As members reorganize the team to fit the work and in turn reshape the work to fit the team, SMAT shows that collective intelligence emerges when organizing becomes as collective as the work itself.

---


### 434. [Real-Time Adaptive Tour Recommendation with Agentic AI](https://arxiv.org/abs/2612.34647)

**<font color=#1a73e8>作者：</font>** Kwan Hui Lim, Aldy Gunawan, Carmen Kar Hang Lee  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Tour-recommendation systems, including the recent wave of LLM-based travel planners, typically stop at plan generation: given a user request, they produce a single itinerary and stop. Once the trip starts, however, tourists are left to handle disruptions such as rain, growing queues, transit breakdowns, or user fatigue. We present AdaptTour, an agentic system that continues replanning after departure; its contribution is the overall control architecture. Mid-trip signals (weather, queue length, transit disruption, user fatigue, and free-text feedback) are fused into a single context snapshot, typed triggers pass through a debounced registry, and a replanner locks the executed prefix and re-optimises the tail, re-enforcing every constraint at each pass: money budget, accessibility, per-member vetoes and boosts, and carbon preference. The LLM is used only to score candidates, with a deterministic fallback for omitted candidates, and to generate the rationale presented to the traveller; selection, sequencing, routing, and constraint checking remain deterministic. Weather is live, while crowd, transit, and fatigue are simulated for the demonstration and explicitly labelled as such in the interface. The system provides a curated five-city catalogue of POIs (Singapore, Melbourne, London, New York, Paris), per-city fare tables, five travel modes, and OSRM-routed map polylines cached on disk for offline-capable visualisation. Source code, tests, and JSONL scenario traces are publicly available to support reproduction.

---


### 435. [Attention Meets Artifacts: Bi-level Temporal Re-Alignment for AIGV Detection](https://arxiv.org/abs/2612.34654)

**<font color=#1a73e8>作者：</font>** Mingyi Zhu, Jiamu Sun, Ke-Yue Zhang 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent advances in video generation have raised growing security concerns, making AI-generated video (AIGV) detection increasingly essential. Existing methods predominantly rely on Multi-modal Large Language Models (MLLMs), but overlook the discrepancies among samples produced by different generation paradigms. Empirically, we find that MLLM-based detectors exhibit pronounced performance imbalance across different generation paradigms, with a notable weakness on image-to-video (I2V) samples. We attribute this to Temporal Artifact-Attention Misalignment. In particular, unlike entirely synthesized T2V samples, I2V samples are conditioned on a real initial image, and thus the forgery artifacts become progressively more pronounced toward later frames. The LLM decoder, however, attends predominantly to earlier frames owing to its causal attention mechanism; as a result, the most discriminative forgery cues in later frames are left largely unattended. To accommodate diverse generation paradigms, we propose a joint optimization strategy termed Bi-level Temporal Re-Alignment (BiTRA) that operates at both the extrinsic and intrinsic levels. Specifically, at the extrinsic level, we introduce "Selective Hierarchical Artifact Injection", an adaptive query mechanism that establishes an additional cross-attention pathway for global forgery information access, leveraging a temporal-artifact prior for discriminative information selection. At the intrinsic level, "Temporal Attention Smoother" is guided by the Kullback-Leibler margin loss to mitigate the excessive attention bias inherent in the LLM decoder. Extensive experiments demonstrate the effectiveness of our designs on all generation paradigms and confirm our superiority over existing state-of-the-art methods.

---


### 436. [BridgeJEV: Decoupling Causal Bias and Bridging Pathology Vision for Unified Histopathology Classification](https://arxiv.org/abs/2612.34670)

**<font color=#1a73e8>作者：</font>** Yonghuang Wu, Dongqing Xie  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Unifying organ-specific histopathology classifiers inside one vision--language model (VLM) faces two coupled problems. General medical vision encoders miss fine cellular morphology captured by pathology foundation models, while causal attention over serialized options ties predictions to display order. We propose BridgeJEV, a single-pass Jev classifier that scores arbitrary text options without fixed heads. BridgeJEV injects frozen Virchow2 features into MedGemma-4B via a zero-initialized residual branch (PathoBridge), isolates candidate spans under shared positional origins, and scores them with an equivariant set head. Across six benchmarks spanning four organs and 37 classes, one BridgeJEV model achieves 67.93% Mean Balanced Accuracy. It matches six fine-tuned Virchow2 specialists and surpasses unified autoregressive VLMs by 3.9--5.3 pp under matched training. Adding pathology vision under causal attention alone amplifies order bias, whereas pairing bridging with candidate isolation gains +3.73 pp over native PathJev. Candidate isolation cuts prediction flips under option reversal to 0.21%.

---


### 437. [LiveGeneBench: Evaluating Autonomous AI Agents on Prospective Human Genetic Discovery and Mechanistic Translation](https://arxiv.org/abs/2612.34691)

**<font color=#1a73e8>作者：</font>** Shuqi Lu, Hongwang Xiao, Hui Wang 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Translating human genetic associations into causal disease genes, functional variants, and mechanistic explanations lies at the heart of genomic medicine and drug target discovery. While LLM-powered autonomous AI agents are rapidly transforming coding and research workflows, we still lack a rigorous test of whether they can conduct end-to-end scientific discovery in human genetics.
We introduce LiveGeneBench, a continuously extensible benchmark and standardized research environment that converts newly published wet-lab and clinical discoveries (2022-2026) into prospective agent tasks solved inside a time-locked pre-2022 multi-omics sandbox paired with blinded GWAS summary statistics, bioinformatics toolchains, and controlled date-gated web search. Designed to test tool-grounded reasoning rather than prose recall through fine-grained variant rankings, trajectory-grounded mechanistic verification, and target-level temporal splits, it spans Open-Discovery (Hard)---genome-wide nomination of novel clinical disease genes---and Perturbation-V2F (Medium)---coding and noncoding variant-to-function prioritization with decoupled contrastive mechanism probes. Across 16 frontier flagship and compact open-weight agent systems, even the strongest agent (GPT-6.3-Astra) passes only 53.8% of tasks end-to-end (52.5% under positive-variant mechanistic grounding; 0.390 on genome-wide discovery vs. 0.642 on variant prioritization), despite an evidence-availability audit confirming pre-cutoff anchors on most tasks. Diagnostic audits show that sandbox tools substantially improve mechanistic fidelity and variant prioritization over closed-book reasoning and deterministic non-LLM baselines, yet proving mechanisms from raw data, noncoding assay reasoning, abstention under ambiguity, and compute efficiency remain decisive bottlenecks.

---


### 438. [Guideline Induction from Disagreement for Hate Speech Classification](https://arxiv.org/abs/2612.34692)

**<font color=#1a73e8>作者：</font>** Paloma Piot, Eliseo Bao, Javier Parapar  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) can classify hate speech when prompted with a general definition. However, such definitions provide limited guidance for borderline posts on which annotators may disagree. To address this, we propose guideline induction, a method that derives example-grounded classification criteria from annotated posts and uses them in the prompts of LLM classifiers for hate speech classification. We investigate (a) how the choice of induction posts (disagreement, unanimous, or randomly sampled posts) and (b) how the annotation information provided to the guideline writer, including (i) aggregate labels, (ii) individual annotator votes, (iii) target groups, and (iv) annotator demographics, affect the effectiveness of the resulting guidelines. Our results show that induced guidelines improve over zero-shot prompting with a generic hate speech definition. Disagreement posts provide the strongest 80-shot demonstrations, while guidelines induced from these posts and enriched with target-group information perform best for most classifiers. The guidelines also transfer across datasets and platforms and require fewer prompt tokens than few-shot demonstrations, enabling faster inference. Overall, these findings support annotator disagreement as a valuable source for inducing explicit classification criteria that improve hate speech classification across models and datasets, although not in every annotation context.

---


### 439. [Learning from Incomplete Keyword Metadata: Image Tagging for Historical Photo Archives](https://arxiv.org/abs/2612.34714)

**<font color=#1a73e8>作者：</font>** Omkar Gavali, Ratan Sebastian, Anett Hoppe 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> In historical photo archives, images are often tagged with domain-specific keywords that allow experts to retrieve images using the terminology of their field. However, the metadata in these archives is sometimes inaccurate and incomplete. Automated tag generation with computer vision models can extend keyword coverage across a collection and thereby improve keyword-based retrieval. These keywords are typically domain-specific, and models often need to be fine-tuned on the archive's existing annotations. However, since these annotations are incomplete, treating unannotated concepts as negatives during fine-tuning penalises correct predictions of concepts that are present but unannotated, which could lead to models learning incorrect absences of concepts. In this paper, we investigate state-of-the-art models for multi-label visual concept prediction. We suggest fine-tuning of such models using a positive-unlabelled (PU) loss that accounts for missing labels. We first evaluate how well off-the-shelf models representing different model categories (RAM++, SigLIP2, Qwen3-VL) transfer to historical imagery, whose visual domain and vocabulary differ from those of modern benchmarks. We then compare naive fine-tuning with fine-tuning using a positive-unlabelled (PU) loss that accounts for missing labels. Our results on three historic benchmarking photo collections show that PU fine-tuning outperforms naive fine-tuning, supporting more reliable metadata generation for historical photo archives.

---


### 440. [Do World Models Help Vision Language Models Anticipate Driving Risks](https://arxiv.org/abs/2612.34715)

**<font color=#1a73e8>作者：</font>** Han Qi, Wenhao Ding, Shuhong Zheng 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Anticipating hazards gives autonomous vehicles time to respond and requires both semantic scene understanding and prediction of how interactions may evolve. Vision-language models (VLMs) offer semantic reasoning, while world models (WMs) learn to predict future observations or representations. We investigate whether combining these capabilities improves driving safety assessment and which predictive representations are most useful. Our study covers a broad range of WMs, including generative, like Cosmos Predict and Vista, and representation-predictive models, such as VJEPA-2. In our experiments, where we predict whether a safety critical scenario will occur or not using only pre-event observations on the Nexar dashcam dataset, we show that predictive features contributed by WMs improve safety assessment across all evaluated WM-VLM pairings. This benefit also transfers beyond the training dataset to unseen datasets. Our exploration of the design space to combine VLMs and WMs revealed that a simple latent-token concatenation achieves performance comparable to image-space conditioning and supports natural-language safety explanations. WM features improve F1 by 5.2-24.3 percentage points over matched VLM-only baselines across all nine WM-VLM pairings. Cosmos Predict + Qwen3-2B improves F1 over Qwen3-2B alone by up to 15.1 percentage points across three unseen datasets without target-dataset fine-tuning. These findings highlight the value of combining semantic reasoning and learned prediction for anticipatory driving safety.

---


### 441. [RealArt: Bridging Generation and Reconstruction for Articulated 3D Objects](https://arxiv.org/abs/2612.34728)

**<font color=#1a73e8>作者：</font>** Yuxin Yao, Ruining Li, Hirokatsu Kataoka 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reconstructing real-world articulated 3D objects is essential for robotics simulation, virtual reality, and embodied agents. Recent works generate articulated objects from single or multiple images with either 3D generative models or coding agents. However, faithful reconstruction requires recovering the observed object with its correct 3D extent together with its functional parts, and neither approach achieves both. To bridge this gap between generation and reconstruction, we introduce RealArt, a model that takes an image, a partial point cloud from the same view, and a target kinematic condition (part names, connectivity, and optional point prompts). It applies a generative 3D prior to the observed point cloud, completing the unobserved parts while respecting the 3D observation, and generates an articulated 3D mesh that matches both the observed 3D extent and the specified kinematic parts. The kinematic condition also lets users control which internal parts are generated. On the simulation-ready objects of Lightwheel, RealArt outperforms all compared methods in matching the observed 3D extent, while missing the fewest internal parts.

---


### 442. [Evolving Prompts with Visual Evidence for Abnormality Grounding in Rare Neurological Diseases](https://arxiv.org/abs/2612.34736)

**<font color=#1a73e8>作者：</font>** Jun Li, Mingxuan Liu, Jiazhen Pan 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Abnormality grounding localizes abnormal regions in medical images. However, training a grounding model requires paired images and expert annotations, which are scarce for rare neurological diseases. Prompting frozen large vision-language models offers a training-free alternative, but existing prompting strategies can underperform a plain task instruction, and text-based prompt optimizers never see where a prediction goes wrong. Our key insight is that a visual task needs visual feedback: a performance metric tells how well a prompt works, but only an image shows where it fails. We propose dual-momentum, a prompt evolution framework where linguistic momentum refines prompts from their performance history, and visual momentum shows the meta-optimizer its grounding failures. In rare and common disease settings, dual-momentum improves mAP@50 by up to 5.5 points (62% relative) with fewer optimizer calls, and its visual feedback shrinks the grounded region from 1.7-2.0x to 1.1x the lesion area. On unseen rare diseases, dual-momentum outperforms full fine-tuning without updating model weights. Moreover, frontier orchestrators (e.g., GPT-6-Astra) that call it as a tool reach 8.5% higher mAP@50 at half the inference cost.

---


### 443. [Continual Learning from a Year of News: How Data Exposure Shapes Fact Acquisition and Forgetting in LLMs](https://arxiv.org/abs/2612.34737)

**<font color=#1a73e8>作者：</font>** Hippolyte Pilchen, Franck Signe Talla, Romain Fabre 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> While continual pre-training (CPT) is a cost-effective alternative to retraining large language models, how models acquire and retain factual knowledge from naturally occurring data remains poorly understood. We introduce a realistic testbed that sequentially trains models on unseen 2025 Common Crawl News data and evaluates them on 206k generated questions. Our analysis shows that fact acquisition depends mainly on how often a fact is stated and on the diversity of the documents stating it. Frequent statements alone do not guarantee long-term retention; instead, retention depends on the subsequent data distribution. Later mentions of the answer strongly predict retention, especially in related contexts. Interventions on later training data confirm that exposure to the answer entity and its context both drive retention. We confirm that these learning and forgetting dynamics generalize across model families and sizes. We open-source our testbed (pipeline code and QA are available at this https URL) to help the community design better CPT strategies.

---


### 444. [Beyond Source Agreement: Tracing Facts in Multimodal Telephone Games](https://arxiv.org/abs/2612.34741)

**<font color=#1a73e8>作者：</font>** Mengni Zhou, Rui Zhang, Xinyi Mao 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Repeated image captioning and text-to-image generation form a multimodal telephone game in which objects, attributes and relations pass between representations. Source-referenced scores quantify divergence, but do not identify how a currently supported fact reached that outcome. It may have remained explicit, been reconstructed after a caption evidence gap, or replaced a conflicting input value. We introduce a fact-level protocol that follows fixed semantic targets through long chains, comparing each output separately with the original source and the readable evidence in its immediate input. Across three scene cohorts, 479 trajectories and 20 round trips, the protocol identifies source-aligned outputs following both evidence gaps and explicit contradictions. Context-conditioned detail analysis shows why these paths matter: a caption can retain the scene context without establishing a detail, and the next image can either recover the source value or contradict it. Matched embedding analysis provides a complementary view: when both readers detect a loss of support for the same fact, family-equal conditional shares with nondecreasing raw source cosine range from 64.7% to 100% across affected source families. A TIFA-style endpoint QA control declines from 0.948 to 0.823 for Z-Image and from 0.938 to 0.802 for Qwen-Image between rounds 1 and 20, while remaining unable to distinguish continuous support from later reconstruction. Controlled checks further change a repair assessment: grounding the intended object part reveals a benefit hidden by generic evaluation, while input checks show that broader description comparisons need not manipulate the omission they purport to repair. These results distinguish reconstruction success from evidence continuity and motivate reporting source agreement, immediate-input following and the actual target-fact change when assessing preservation and repair.

---


### 445. [Third-Person Imitation without Paired Data via Grounded Subtasks and a Stage-Level World Model](https://arxiv.org/abs/2612.34746)

**<font color=#1a73e8>作者：</font>** Zihao Wang, Chuanyi Zhang, Wenxin Fang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent third-person imitation methods for multi-stage robot manipulation often rely on paired demonstrator and robot data, which are costly to collect for each new demonstrator and camera. While a multimodal large language model (MLLM) can generate a language plan from the demonstration video without such data, the plan lacks the precise positions needed to distinguish similar objects and to determine where each object is placed. To address both of these limitations, we propose the Semantic-Stage Bridged World Model (SSB-WM), a framework that imitates a task from a single demonstration video by reproducing the state change of each manipulation stage. At the core of SSB-WM is a stage-level world model that imagines the robot's scene after each state change. The imagined scene serves as the subgoal of a goal-conditioned policy. Since the world model needs nothing from the video except the state changes, SSB-WM is trained only on the robot's own data and requires no paired data. We further design a parser that converts each state change in the video into a subtask grounded in the robot's scene, without using a large language model. To the best of our knowledge, SSB-WM is the first framework that uses a stage-level world model trained only on the robot's own data to imitate third-person videos. On unseen LIBERO-10 tasks demonstrated by four robot arms, SSB-WM achieves over twice the success rate of a language-plan baseline and outperforms MimicPlay and UniSkill. SSB-WM retains 95% of its success rate when the demonstrator or the camera changes, while the language-plan baseline retains only 80%. SSB-WM also completes over three times as many tasks as the language-plan baseline when imitating the real-world human videos of the WatchAct benchmark. Ablation studies show that the subgoals imagined by the world model generalize better to unseen scenes than subgoals from other sources.

---


### 446. [VAR: Mining Visual Anchors from Vision Encoders for Entity Retrieval in Knowledge-Based Visual Question Answering](https://arxiv.org/abs/2612.34757)

**<font color=#1a73e8>作者：</font>** Yuantian Zhu, Wenxuan Guo, Yuyang Hong 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> In knowledge-based visual question answering (KB-VQA), retrieving the gold document is critical for accurate answers and requires matching the question to entities in the knowledge base. However, standard vision encoders often underemphasize subtle, entity-discriminative cues, entangling them with irrelevant background noise in the final global representation. While recent methods address this via query-side region cropping or knowledge-base-side captioning, they either rely on brittle explicit region selection or incur substantial preprocessing overhead. Moreover, existing verification strategies often rely on binary relevance decisions, discarding the relative strength of visual support among candidates. In this paper, we reveal an overlooked phenomenon: fine-grained, entity-discriminative semantics already persist in high-level token representations, merely underexpressed during global aggregation. We conceptualize these compact, retrieval-critical token subsets as Visual Anchors. Based on this insight, we propose VAR (Visual Anchors for Entity Retrieval), a fine-grained entity retrieval framework. VAR first mines visual anchors and uses them to guide [CLS] updates through the remaining frozen encoder layers, strengthening their contribution to the retrieval representation without pixel-space region extraction or knowledge-base index reconstruction. To further improve gold-document ranking, VAR leverages concise visual-attribute descriptions from top-ranked candidates. Beyond binary verification, VAR uses a VLM calibrator to estimate continuous visual support and trains a lightweight gate to jointly calibrate the relative visual support of a candidate set against their retrieval confidence for Top-1 document correction. Extensive experiments demonstrate that VAR achieves state-of-the-art performance on E-VQA, InfoSeek, and OK-VQA.

---


### 447. [Formal Theorem Proving with Lean World Models](https://arxiv.org/abs/2612.34760)

**<font color=#1a73e8>作者：</font>** Lazar Milikic, Etienne Bamas, Vladyslav Shashkov 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Most recent neural provers write a whole formal proof before Lean checks it, so they run open-loop: without intermediate observations, a wrong assumption about the proof state can derail the attempt. Many also use informal reasoning distilled from larger, more expensive models before writing Lean proofs. We propose to train a \emph{Lean world model}, where the prover predicts Lean's goal states and error messages alongside its proof steps, learning explicit \emph{Lean-level reasoning} from Lean's feedback rather than from a large LLM teacher. Because it predicts errors, it can repair a proof within the same response, using the failed attempt and its predicted diagnosis. We train 4B and 8B Qwen3 models by supervised fine-tuning on feedback-annotated proofs followed by reinforcement learning (GRPO), and compare them with a standard prover trained through the same stages on targets without Lean annotations. After GRPO, the 8B world-model prover reaches $75.54\%$ mean pass@32 on miniF2F and $16.35\%$ on ProofNet, against $70.36\%$ and $13.93\%$ for the standard prover. Without informal reasoning, the world-model prover nearly matches the standard prover with distilled reasoning on miniF2F and leads it on ProofNet. As a bonus, the world-model prover can spot many of its own mistakes before Lean checks its proofs. It flags $70.6\%$ of attempts that Lean rejects on miniF2F ($98.5\%$ precision) and $58.7\%$ on ProofNet ($100\%$ precision). We release the data and models on Hugging Face and the code on GitHub.

---


### 448. [PaperTrail: Learning to Conduct Scientific Inquiry through Evidence-Grounded Tool Use](https://arxiv.org/abs/2612.34765)

**<font color=#1a73e8>作者：</font>** Xuan Dong, Huanyang Zheng, Tianhao Niu 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Scientific research requires agents to retrieve literature, interpret multimodal content, and synthesize evidence across papers. However, we observe three main challenges in developing such agents: (1) the scarcity of high-quality multimodal tasks requiring cross-paper and cross-figure evidence integration, (2) the lack of reliable task verification and effective tool-use trajectories, and (3) the limited availability of capable scientific research agents. To address these challenges, we propose EviTrace, a pipeline that constructs complex, evidence-grounded research tasks through collaborative generation and verification, ensuring unambiguous visual references and essential evidence integration. We further collect verified tool-use trajectories through real-tool rollouts and systematic filtering. We train two \textbf{PaperTrail agents by fine-tuning Qwen3.5-4B and Ministral 3 8B on these trajectories and then applying direct preference optimization. Both agents improve on their respective backbones across EpiBench, PaperMind, and the scientific-paper subset of MM-BrowseComp. The Qwen3.5 variant achieves state-of-the-art performance among the models up to 8B in our evaluation and outperforms the 35B Sage-A1.5 on three of four PaperMind tasks.

---


### 449. [Temporal Wave Intelligence: Damped Complex Resonators and Phase-Coherent Attention for Language Models Without Positional Embeddings](https://arxiv.org/abs/2612.34766)

**<font color=#1a73e8>作者：</font>** Dejan Dodić, Srđan Jovković, Dejan Blagojević  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Positional encodings of Transformers either fail beyond the training length or impose one fixed distance penalty on every input. We introduce Temporal Wave Intelligence (TWI), a decoder without positional embeddings. Each block feeds the sequence through damped complex resonators with token-dependent memory and then through an attention layer whose queries and keys are built from the amplitude and phase of the resonator state. A distance penalty with an input-dependent horizon folds exactly into the dot product, so TWI runs on an unmodified FlashAttention kernel at 4 to 8% extra cost. We compared TWI with ALiBi, KERPLE, FIRE, RoPE, YaRN and the Forgetting Transformer (FoX) at 13M to 350M parameters, training on 512-token sequences under equal time and equal steps. TWI has the lowest perplexity from 512 to 8192 tokens at 13M, 31M and 125M, except against FoX at 8192 tokens at 13M. At 125M with equal steps it leads ALiBi by 4.2% at 512 tokens and stays ahead at 32,768 tokens. At 350M it is within 0.5% of ALiBi inside the training length and 2.5 to 2.9% better beyond it. It matches ALiBi on four zero-shot tasks, lowers LAMBADA perplexity by 11.8% and gives a hidden passkey a higher probability. Pre-registered ablations show that the gain comes from the resonator phase together with the query-dependent horizon. Without the phase, perplexity at 8192 tokens rises by 13.6 to 19.8%. A resonator in front of ALiBi attention does not reproduce it. The advantage appears after about two training tokens per parameter.

---


### 450. [ClarifyVA: Uncertainty-Aware Proactive Clarification for Human-LLM Agent Collaborative Visual Analytics](https://arxiv.org/abs/2612.34785)

**<font color=#1a73e8>作者：</font>** Yuheng Zhao, Xinhang Xie, Yicheng Gao 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Large language model (LLM) agents increasingly support visual analytics by generating data processing, statistical analysis, and visualization workflows from natural-language queries. However, ambiguous queries can produce plausible workflows that misalign with users' latent intent, requiring costly post-hoc correction. Preventing such misalignment requires agents to identify consequential ambiguity before execution while avoiding unnecessary interruptions. We introduce ClarifyVA, an uncertainty-aware proactive clarification framework for agentic visual analytics that uses a decision-theoretic method for determining what and whether to clarify. ClarifyVA approximates uncertainty about users' latent analytical intent through a belief distribution over generated candidate plans and identifies key divergent decision dimensions among plans. It selects clarification questions by balancing their expected value of clarification against interaction cost to decide whether and what to clarify. User responses will update the plan belief across multi-turn collaboration, progressively constraining the agent's execution. We implement ClarifyVA as an interactive prototype and evaluate it through a technical evaluation, case studies, and a user study. ClarifyVA improved outcome accuracy and clarification quality on controlled tasks, supported open-ended expert analysis, and increased perceived alignment and trust while reducing workload. These results demonstrate that proactive clarification can support more reliable and efficient human-LLM agent visual analytics.

---


> [!TIP]
> 当前位于：**401-450**（第 9/12 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | **401-450** | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-578](./part-12.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
